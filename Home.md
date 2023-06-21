# Setup Instructions

Follow these steps to set up the environment:

1. **Clone the repository**  
Use the following command to clone the repository:
```
git clone https://github.com/FVNRLS/ft_transcendence.git
```

2. **Switch to the specific branch**  
Use this command to switch to the 'make_42_auth_optional' branch:
```
git checkout make_42_auth_optional
```

3. **Copy the .env file**  
Copy the .env file inside the docker folder.

4. **Build and run the Docker container**  
Execute the following command to build and start your Docker container:
```
docker-compose up --build
```

5. **Enter the Docker container**  
Access the Docker container by running:
```
docker exec -it nest_js bash
```

6. **Run the migration command**  
Execute the following command to create a new migration:
```
npx prisma migrate dev --create-only
```
When prompted for a name for the new migration, enter 'some_name' or any name of your choice.

7. **Push the database changes**  
Use this command to push the changes to the database:
```
npx prisma db push
```

8. **Access the web interface**
Open a browser and go to `localhost:3000`.

