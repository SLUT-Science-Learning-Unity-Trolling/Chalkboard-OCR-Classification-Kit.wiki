# `auth`¶

`api.routers.auth`

##  `api.routers.auth` ¶

### Classes¶

### Functions¶

####  `auth_user(data, container)` `async` ¶

Эндпоинт для авторизации пользователя с установкой JWT в cookie.


    
    
    @post(
        "/auth/login",
        status_code=HTTP_201_CREATED,
        dto=DataclassDTO[UserLoginDTO],
        return_dto=DataclassDTO[UserDTO],
    )
    async def auth_user(
        data: UserLoginDTO,
        container: Container,
    ) -> Response:
        """Эндпоинт для авторизации пользователя с установкой JWT в cookie."""
        auth_service = container.resolve(AuthService)
    
        try:
            user, token = await auth_service.auth_existing_user(
                identifier=data.identifier,
                password=data.password,
            )
    
            response = Response({"user": UserDTO.fromrow(user.__dict__)})
            response.set_cookie(
                key="token",
                value=token,
                httponly=True,
                secure=True,
                samesite="strict",
                path="/",
            )
            return response
    
        except InvalidEmailOrPassword as e:
            print(f"Unexpected error: {str(e)}")
    
            raise HTTPException(
                status_code=500, detail="Internal server error occurred"
            )
      
  
  
####  `get_me(current_user)` `async` ¶

Эндпоинт возвращает данные текущего пользователя.


    
    
    @get(
        "/me", dependencies={"current_user": Provide(AuthService.get_current_user)}
    )
    async def get_me(current_user: UserDTO | None) -> dict[str, Any]:
        """Эндпоинт возвращает данные текущего пользователя."""
        if current_user:
            return {"success": True, "user": current_user}
    
        return {
            "success": False,
            "message": "Пользователь не зарегистрирован или не найден в системе",
        }
      
  
  
####  `logout_user()` `async` ¶

Эндпоинт выхода из профиля. Удаляет JWT из cookie, разлогинивая пользователя.


    
    
    @post("/auth/logout", status_code=HTTP_200_OK)
    async def logout_user() -> Response:
        """Эндпоинт выхода из профиля.
        Удаляет JWT из cookie, разлогинивая пользователя.
        """
        response = Response({"detail": "Logged out successfully"})
        response.delete_cookie(
            key="token",
            path="/",
        )
    
        return response
      
  
  