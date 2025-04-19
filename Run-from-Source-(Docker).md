1. Create `api/.env.docker.development` (Check `api/.env.docker.example`)

2. Create `backend/.env.docker.development` (Check `backend/.env.docker.development.example`)

3. Create `fontend/.env.docker.development` (Check `frontend/.env.docker.development.example`)

4. Start the development environment:

   ```bash
   docker-compose -f docker-compose.dev.yml up -d
   ```

5. Access the services:

   - Frontend: http://localhost:8080
   - Backend: http://localhost:3001
   - API: http://localhost:4002
   - MongoDB Express: http://localhost:8084