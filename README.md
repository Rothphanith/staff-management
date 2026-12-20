# Staff Management with Vue

A small school staff directory built with Vue 3, JavaScript, CSS, and Vite. It includes six sample records, including Alex Morgan from the staff profile example.

## 1. Open the folder in VS Code

Extract the ZIP. In VS Code, select **File → Open Folder**, then choose the `staff-management-vue` folder that contains `package.json`. Open **Terminal → New Terminal**.

## 2. Check Node.js and install the packages

Use Node.js 22.18+ in the 22.x series, or Node.js 24.12+. Run these commands in the VS Code terminal.

```bash
node -v
npm -v
npm ci
```

If the terminal can't find Node.js, install a supported version from [nodejs.org](https://nodejs.org/en/download) and reopen VS Code. If Windows PowerShell blocks `npm.ps1`, open a **Command Prompt** terminal profile in VS Code and rerun the commands.

## 3. Run the app

```bash
npm run dev
```

Open the **Local** address shown in the terminal. The default is [http://localhost:5173](http://localhost:5173). Keep the terminal running while using the app. Press **Ctrl+C** in the terminal to stop the server.

## 4. Try the staff workflow

1. Click **Alex Morgan** to open a sample profile.
2. Click **Add staff**. Enter a sample name, job title, and email, then select a department and status.
3. Find your new record with the search box. Try filtering by department and status.
4. Click **Edit** on your new record and change its status to **On leave**. Check that the dashboard count updates.
5. Refresh the page and confirm that your edit is still there.
6. Open **Edit → Delete** and confirm the deletion on the record you added.

Changes are saved in the current browser's local storage for the exact address in use. A different browser, device, or port has its own data. This practice project uses sample data and runs without a shared database or sign-in.

## 5. Read and customize the Vue files

| File | What to change |
| --- | --- |
| `src/staff.js` | Change the departments, statuses, or sample profiles. |
| `src/components/StaffDialog.vue` | Edit the profile view and the add/edit form. |
| `src/App.vue` | Follow the search, filters, summary counts, and browser storage. |
| `src/style.css` | Change the colors, sizes, and responsive layout. |

Sample profiles are loaded on the first visit to an address. To check changes to the sample data after saving your own records, open the same address in a private browser window.

In `App.vue`, Vue's `ref` holds the directory and filter values. The `computed` results update when those values change. Vue's `v-model` connects the form fields to the data, and `v-for` renders each matching record.

## 6. Check the production build

```bash
npm run build
npm run preview
```

The build writes the compiled app to `dist/`. Open the Local address printed by the preview command.

## Optional. Push this project to a new GitHub repository

Create an empty repository on GitHub without a README, license, or .gitignore. Then run these commands in the project folder. Replace `YOUR-USERNAME` with your GitHub username and update the repository name if you chose a different one.

```bash
git init
git add .
git commit -m "Create Vue staff management project"
git branch -M main
git remote add origin https://github.com/YOUR-USERNAME/staff-management-vue.git
git push -u origin main
```
