## Authentication Module

This module handles user authentication using JWT tokens.

### Functions

#### login(email, password)
- Validates user credentials against database
- Generates JWT token with 24h expiry
- Returns user object with token

#### logout(userId)
- Invalidates the JWT token
- Clears session from Redis cache
- Logs the logout event

### Security Concerns
- Passwords are hashed using bcrypt with salt rounds of 10
- JWT secret is stored in environment variables
- Rate limiting applied: max 5 attempts per minute

### Known Issues
- No refresh token implementation yet
- Session not invalidated on password change
- Missing 2FA support

### TODO
- Add OAuth2 support
- Implement refresh tokens
- Add rate limiting per IP
