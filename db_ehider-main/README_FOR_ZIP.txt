This archive contains an annotated StreamHub backend using the native MongoDB driver.
Files are documented in-line with comments explaining purpose, inputs, outputs and design choices.

Run instructions:
1. Copy .env.example to .env and update MONGO_URI if needed.
2. npm install
3. npm run seed   # to import data/data.csv
4. npm run dev    # to start server with nodemon

API base: http://localhost:3000/api
