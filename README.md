# express_ts_setup
✅ 🚀 Complete Setup (copy this flow)
🧱 1. Create project
mkdir my-backend
cd my-backend
npm init -y
📦 2. Install packages
npm install express
npm install -D typescript tsx @types/node @types/express
⚙️ 3. Create tsconfig.json
npx tsc --init

Replace with:

{
  "compilerOptions": {
    "target": "ES2022",
    "module": "NodeNext",
    "moduleResolution": "NodeNext",
    "strict": true
  }
}
📄 4. Update package.json
{
  "type": "module",
  "scripts": {
    "dev": "tsx watch server.ts"
  }
}
🧠 5. Create server file
server.ts
import express from "express";

const app = express();
const PORT = 3000;

app.use(express.json());

app.get("/api/health", (req, res) => {
  res.send("Server is running 🚀");
});

app.listen(PORT, () => {
  console.log(`Server running on http://localhost:${PORT}`);
});
▶️ 6. Run server
npm install   # important (installs tsx)
npm run dev
🌐 Test

Open:

http://localhost:3000/api/health
🧠 REMEMBER (only 3 rules)
✅ 1. Use import
import express from "express";
✅ 2. For your own files → add .js
import { x } from "./file.js";
✅ 3. Use tsx to run
npm run dev
