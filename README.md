# Maintenance Page

A simple, elegant maintenance page for Property Tectonics with a countdown timer and automatic refresh.

## Features

- Responsive design that works on all devices
- 30-minute countdown timer
- Real-time clock display
- Animated maintenance status badge
- Auto-refresh when timer reaches zero
- Gradient background with smooth animations

## Create Azure Static Web App

### Prerequisites
- Azure CLI installed (version 2.6x or later)
- Azure subscription

### Create the Static Web App

1. **Sign into Azure CLI**:
   ```powershell
   az login
   ```

2. **Create a resource group**:
   ```powershell
   az group create -n swa-maintenance-rg -l uksouth --query "properties.provisioningState"
   ```

3. **Create the static web app**:
   ```powershell
   az staticwebapp create -n swa-maintenance-page -g swa-maintenance-rg --query "defaultHostname"
   ```

   This returns the URL of your static web app.

## Deployment

### Deploy to Azure Static Web Apps

1. **Install SWA CLI** (if not already installed):
   ```powershell
   npm install -g @azure/static-web-apps-cli
   ```

2. **Deploy using your deployment token**:
   
   **Important:** Run the command from the *parent* directory (not from inside the project folder):
   
   ```powershell
   cd C:\Code
   swa deploy C:\Code\MaintenancePage\ --deployment-token <your-token> --env production
   ```
   
   **Note:** Do NOT run the command while inside `C:\Code\MaintenancePage` - this triggers a path concatenation bug in the SWA CLI.

3. **Verify deployment**:
   - Visit your Static Web App URL
   - The maintenance page should be live

### Build Step

**No build step is required** for this static HTML maintenance page. The build commands (`swa build`, `npm run build`) are only needed for frameworks like React, Angular, or Vue that require compilation. Since this is a simple HTML page with inline CSS and JavaScript, you can deploy it directly.

### Alternative Deployment Methods

#### Using GitHub Actions (Recommended for CI/CD)
1. Push your code to a GitHub repository
2. Connect the repository to your Azure Static Web App
3. Azure automatically creates a workflow file
4. Every push triggers automatic deployment

#### Using Azure CLI
```powershell
az staticwebapp deploy --app-name <your-app-name> --source .
```

## File Structure

```
MaintenancePage/
├── index.html          # Main maintenance page
├── logo.jpg           # Property Tectonics logo
├── app_offline.gif    # Maintenance animation
└── README.md          # This file
```

## Customization

### Change Countdown Duration
Edit line 187 in `index.html`:
```javascript
let timeLeft = 30 * 60; // Change 30 to desired minutes
```

### Update Colors
Modify the gradient in the `<style>` section:
```css
background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
```

### Modify Message
Update the content in the `.message` div within `index.html`.

## Requirements

- Azure Static Web Apps resource
- SWA CLI or Azure CLI for deployment
- Valid deployment token (for SWA CLI)

## Support

For issues or questions, contact the Property Tectonics development team.
