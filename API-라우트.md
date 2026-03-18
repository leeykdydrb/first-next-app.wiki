## API 라우트
### 1. API 라우트 구조
```
app/api/
├── auth/
│   ├── [...nextauth]/
│   │   └── route.ts
│   ├── login/
│   │   └── route.ts
│   └── refresh/
│       └── route.ts
├── user/
│   ├── [id]/
│   │   └── route.ts
│   └── route.ts
└── role/
    ├── [id]/
    │   └── route.ts
    └── route.ts
```

### 2. API 라우트 생성
- 사용자 API 예시 (app/api/user/route.ts)
```typescript
import { withPermissionGuard } from "@/lib/auth/withPermissionGuard";
import { ApiResponse } from "@/lib/api/apiResponse";
import type { UserData, UserInput } from "@/types/user";
import { prisma } from "@/lib/prisma";
import { NextRequest } from "next/server";
import { hashPassword, validatePassword } from "@/utils/passwordUtils";

export const GET = withPermissionGuard('user.read', async (req: NextRequest) => {
  const { searchParams } = new URL(req.url);
  const search = searchParams.get('search');
  const roleId = searchParams.get('roleId');
  const isActive = searchParams.get('isActive');

  const where: {
    OR?: Array<{
      name?: { contains: string; mode: 'insensitive' };
      email?: { contains: string; mode: 'insensitive' };
    }>;
    roleId?: number;
    isActive?: boolean;
  } = {};

  // 검색 조건
  if (search) {
    where.OR = [
      { name: { contains: search, mode: 'insensitive' } },
      { email: { contains: search, mode: 'insensitive' } }
    ];
  }

  // 역할 필터
  if (roleId && roleId !== 'all') {
    where.roleId = Number(roleId);
  }

  // 활성 상태 필터
  if (isActive !== null && isActive !== undefined) {
    where.isActive = isActive === 'true';
  }

  const users = await prisma.user.findMany({
    where,
    include: {
      role: {
        select: {
          id: true,
          name: true,
          displayName: true,
        },
      },
      profile: {
        select: {
          id: true,
          bio: true,
        },
      },
      userPermissions: {
        include: {
          permission: {
            include: {
              category: true,
            },
          },
        },
      },
    },
    orderBy: { name: "asc" },
  });

  return ApiResponse.success<UserData[]>(users);
});

export const POST = withPermissionGuard('user.create', async (req) => {
  const { id, name, email, password, isActive,roleId, bio, permissionIds }: UserInput = await req.json();

  // 아이디 중복 체크
  const existingUserById = await prisma.user.findUnique({
    where: { id },
  });

  if (existingUserById) {
    return ApiResponse.error("이미 존재하는 아이디입니다.", 400);
  }

  // 이메일 중복 체크
  const existingUserByEmail = await prisma.user.findUnique({
    where: { email },
  });

  if (existingUserByEmail) {
    return ApiResponse.error("이미 존재하는 이메일입니다.", 400);
  }

  // 비밀번호가 없으면 에러 반환
  if (!password) {
    return ApiResponse.error("비밀번호는 필수입니다.", 400);
  }

  // 비밀번호 유효성 검증
  const passwordValidation = validatePassword(password);
  if (!passwordValidation.isValid) {
    return ApiResponse.error(passwordValidation.message, 400);
  }

  // 비밀번호 암호화 (salt rounds: 10)
  const hashedPassword = await hashPassword(password, 10);

  // 사용자 생성
  const newUser = await prisma.user.create({
    data: {
      id,
      name,
      email,
      password: hashedPassword, // 암호화된 비밀번호 저장
      roleId,
      isActive: isActive,
      profile: bio ? {
        create: { bio }
      } : undefined,
      userPermissions: {
        create: (permissionIds || []).map((permissionId) => ({
          permissionId,
          granted: true,
        })),
      },
    },
    include: {
      role: {
        select: {
          id: true,
          name: true,
          displayName: true,
        },
      },
      profile: {
        select: {
          id: true,
          bio: true,
        },
      },
      userPermissions: {
        include: {
          permission: {
            include: {
              category: true,
            },
          },
        },
      },
    },
  });

  return ApiResponse.success<UserData>(newUser, "사용자가 성공적으로 등록되었습니다.");
});
```

### 3. API 응답 형식
- ApiResponse 클래스 (lib/api/apiResponse.ts)
```typescript
import { NextResponse } from "next/server";

export const ApiResponse = {
  success: <T>(data: T, message?: string) => {
    return NextResponse.json({
      success: true,
      message: message || "요청이 성공적으로 처리되었습니다.",
      data,
    });
  },
  
  error: (message: string, status: number = 400) => {
    return NextResponse.json(
      { success: false, message, data: null },
      { status }
    );
  },
  
  unauthorized: (message: string = "인증되지 않은 요청입니다.") => {
    return NextResponse.json(
      { success: false, message, data: null },
      { status: 401 }
    );
  }
};
```

### 4. 인증 및 권한 가드
- withAuthGuard: 기본 인증 체크
- withPermissionGuard: 권한 기반 접근 제어
- 자동 에러 처리: 인증/권한 실패 시 자동 응답 처리
```typescript
// 인증 가드 사용 예시
export const GET = withAuthGuard(async (req, context) => {
  // 인증된 사용자만 접근 가능
  const userId = req.auth.user?.id;
  // ... 비즈니스 로직
});

// 권한 가드 사용 예시
export const POST = withPermissionGuard('user.create', async (req, context) => {
  // 'user.create' 권한이 있는 사용자만 접근 가능
  // ... 비즈니스 로직
});
```

### 5. 동적 라우팅 및 파라미터 처리
- 동적 세그먼트: [id] 형태의 동적 경로
- 파라미터 검증: URL 파라미터 유효성 검사
```typescript
import { withAuthGuard } from "@/lib/auth/withAuthGuard";
import { withPermissionGuard } from "@/lib/auth/withPermissionGuard";
import { ApiResponse } from "@/lib/api/apiResponse";
import type { PermissionData, PermissionInput } from "@/types/permission";
import { prisma } from "@/lib/prisma";
import { NextRequest } from "next/server";

type HandlerContext = {
  params: Promise<Record<string, string>>;
};

// GET /api/permission/[id] - 특정 권한 조회
export const GET = withAuthGuard(async (_req, context: HandlerContext) => {
  try {
    const params = await context.params;
    const permissionId = parseInt(params.id);

    if (isNaN(permissionId)) {
      return ApiResponse.error("유효하지 않은 권한 ID입니다.", 400);
    }

    const permission = await prisma.permission.findUnique({
      where: { id: permissionId },
      include: {
        category: {
          include: { group: true }
        },
        rolePermissions: {
          include: {
            role: {
              select: { id: true, name: true, displayName: true }
            }
          }
        },
        userPermissions: {
          include: {
            user: {
              select: { id: true, name: true, email: true }
            }
          }
        },
        menuPermissions: {
          include: {
            menu: {
              select: { id: true, title: true, path: true }
            }
          }
        }
      }
    });

    if (!permission) {
      return ApiResponse.error("권한을 찾을 수 없습니다.", 404);
    }

    return ApiResponse.success<PermissionData>(permission);
  } catch (error) {
    console.error('Permission fetch error:', error);
    return ApiResponse.error("권한 조회 중 오류가 발생했습니다.", 500);
  }
});
```