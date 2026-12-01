## 🎴 Install Node.js

```bash
# Node.js 22.x LTS (stable)
curl -fsSL https://deb.nodesource.com/setup_22.x | sudo bash -
# Node.js 24.x LTS (latest)
curl -fsSL https://deb.nodesource.com/setup_24.x | sudo bash -
# Node.js 26.x LTS (latest)
curl -fsSL https://deb.nodesource.com/setup_26.x | sudo bash -

sudo nala install -y nodejs
```

## 📦 Global NPM Packages

```bash
sudo npm install -g npm@latest corepack@latest npm-check-updates typescript pnpm@latest yarn vite
sudo npm config set allow-scripts=pnpm,yarn --location=user

# Check for outdated global packages
sudo npm outdated -g --depth=0

# Update all global packages
sudo npm update -g
```
