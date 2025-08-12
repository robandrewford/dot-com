# VS Code Remote-SSH Setup for Namecheap Hosting

Complete guide to set up VS Code with Remote-SSH extension to connect to your Namecheap hosting environment.

## Prerequisites
- VS Code installed with Remote-SSH extension
- MacBook with Terminal access
- Namecheap hosting account with cPanel access

## Step 1: Generate SSH Keys on MacBook

### 1.1 Open Terminal
Press `Cmd + Space`, type "Terminal", and press Enter.

### 1.2 Generate SSH Key Pair
Run the following command (replace with your actual email):
```bash
ssh-keygen -t rsa -b 4096 -C "your-email@example.com"
```

### 1.3 Accept Default Location
When prompted for file location, press Enter:
```
Enter file in which to save the key (/Users/yourusername/.ssh/id_rsa):
```

### 1.4 Set Passphrase
Enter a passphrase for security (recommended) or press Enter twice for no passphrase:
```
Enter passphrase (empty for no passphrase):
Enter same passphrase again:
```

### 1.5 Verify Keys Created
Check that both keys were generated:
```bash
ls -la ~/.ssh/
```
You should see `id_rsa` (private key) and `id_rsa.pub` (public key).

### 1.6 Copy Public Key to Clipboard
```bash
cat ~/.ssh/id_rsa.pub | pbcopy
```

## Step 2: Import SSH Key to Namecheap cPanel

### 2.1 Access cPanel
Log into your Namecheap hosting cPanel.

### 2.2 Navigate to SSH Access
- Find "SSH Access" in the cPanel menu
- Click on "Manage SSH Keys"

### 2.3 Import Existing Key
- Click "Import Key"
- Fill in the import form:
  - **Key Name**: `id_rsa` (or your preferred name)
  - **Private Key**: Leave this field empty
  - **Passphrase**: Enter the passphrase you set (if any)
  - **Public Key**: Paste your public key (already in clipboard)

### 2.4 Complete Import
Click "Import" to add your key.

### 2.5 Authorize the Key
- Click "Manage" next to your imported key
- Click the "Authorize" button to enable SSH access

## Step 3: Gather Connection Details

You'll need the following information:
- **Server**: Your domain name or server IP from Namecheap | robandrewford.com 162.213.255.39
- **Port**: `21098` (standard for Namecheap shared hosting) | todo
- **Username**: Your cPanel username | robanrtk

## Step 4: Configure VS Code Remote-SSH

### 4.1 Open VS Code
Launch Visual Studio Code.

### 4.2 Access SSH Configuration
- Open Command Palette: `Cmd + Shift + P`
- Type and select: `Remote-SSH: Connect to Host...`
- Select: `Configure SSH Hosts...`
- Choose: `~/.ssh/config`

### 4.3 Add Server Configuration
Add the following configuration to the file:
```
Host namecheap-server
    HostName your-domain.com
    User your-cpanel-username
    Port 21098
    IdentityFile ~/.ssh/id_rsa
```

**Replace the placeholders:**
- `your-domain.com` → Your actual domain or server IP
- `your-cpanel-username` → Your cPanel username

### 4.4 Save Configuration
Save the file with `Cmd + S`.

## Step 5: Connect to Remote Server

### 5.1 Initiate Connection
- Open Command Palette: `Cmd + Shift + P`
- Type and select: `Remote-SSH: Connect to Host...`
- Select: `namecheap-server` (the host we configured)

### 5.2 Complete Connection
- VS Code will open a new window
- Enter your SSH key passphrase if prompted
- Wait for the connection to establish

### 5.3 Verify Connection
Once connected, you should see:
- The remote hostname in VS Code's status bar
- Ability to open folders on the remote server
- Terminal access to the remote environment

## Troubleshooting Tips

### Connection Issues
- Verify SSH is enabled in your Namecheap hosting plan
- Double-check the port number (21098 for shared hosting)
- Ensure the public key is properly authorized in cPanel

### Authentication Problems
- Confirm the SSH key is properly imported and authorized
- Verify the private key path in your SSH config
- Check that your passphrase is correct

### VS Code Issues
- Try reloading the VS Code window
- Restart VS Code if the connection fails
- Check the Remote-SSH extension logs for error details

## Next Steps

After successful connection:
1. Open a remote folder: `File > Open Folder`
2. Install extensions on the remote server as needed
3. Start developing with full remote capabilities

---

**Note**: Keep your private key (`~/.ssh/id_rsa`) secure and never share it. Only the public key (`.pub`) should be uploaded to servers.