# **Page: Configuration and Logging**

#### **Configuration Guide**

##### **1. NGINX Configuration**
- Update the `block.nginx` file to include your server's Certificate PEM and Private Key.
- Deploy the updated configuration to your NGINX server.
- Use **Cloudflare's free Strict SSL** for enhanced features like `RayID` and `RealIP` logging. Avoid using CertBot for this setup.

Example of an NGINX configuration snippet:
```nginx
server {
    listen 443 ssl;
    server_name example.com;

    ssl_certificate /path/to/your/certificate.pem;
    ssl_certificate_key /path/to/your/private.key;

    location / {
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header CF-Connecting-IP $http_cf_connecting_ip;
    }
}
```

##### **2. PHP Script Configuration**
- Update `serve.php` with the appropriate file paths:
  ```php
  $directory = '/srv/mount/files/'; // Directory for file storage
  $tosFile = __DIR__ . '/tos_violations.json'; // JSON file for flagged data
  ```
- Ensure the directory exists and is writable by the server.

##### **3. Directory Permissions**
- Grant the webserver `write` permissions for the following:
  - File Upload Directory (`/srv/mount/files/`)
  - Logs Directory (`/srv/mount/logs/`)

Linux Command Example:
```bash
sudo chmod -R 755 /srv/mount/files/
sudo chmod -R 755 /srv/mount/logs/
```

##### **4. File Type Restrictions**
- Block execution of potentially harmful files (e.g., `.php`, `.sh`, `.html`).
- Define these restrictions in the PHP script:
  ```php
  $blockedExtensions = ['php', 'sh', 'html', 'exe'];
  ```

##### **5. Maximum File Size**
- Default: `70MB`. Update the limit in the PHP script to suit your requirements:
  ```php
  ini_set('upload_max_filesize', '70M');
  ini_set('post_max_size', '70M');
  ```

##### **6. Upload Cooldown**
- Default: 1 minute. Update the cooldown in the PHP script:
  ```php
  $uploadCooldown = 60; // Time in seconds
  ```

---

#### **Logging Setup**

##### **1. Default Logging Behavior**
- Uploaded files are logged with the following details:
  - Original File Name
  - Renamed File Name
  - Upload Timestamp
  - Real IP Address of the User

##### **2. Cloudflare Integration**
- Enhance logs with Cloudflare headers:
  - `CF-Connecting-IP` for accurate user IPs.
  - `CF-Ray` for request tracking.

##### **3. Modify Logging Behavior**
- Update logging paths in `index.php`:
  ```php
  $uploadDir = '/srv/mount/files/';
  $logDir = '/srv/mount/logs/';
  ```
- Logs are stored in the `/srv/mount/logs/` directory by default.

##### **4. Log File Format**
- Logs are saved in HTML or JSON format:
  - Example log entry:
    ```json
    {
        "timestamp": "2024-12-01T12:00:00Z",
        "real_ip": "192.168.1.1",
        "uploaded_file": "example.txt",
        "new_file_name": "unique-id-example.txt"
    }
    ```

##### **5. Access Control for Logs**
- Protect the logs directory using authentication mechanisms:
  - **HTTP Authentication** (e.g., `.htpasswd` with Apache).
  - **Zero Trust Network Access (ZTNA)** for stricter controls.

Example `.htaccess` for Apache:
```apache
AuthType Basic
AuthName "Restricted Area"
AuthUserFile /path/to/.htpasswd
Require valid-user
```

##### **6. Error Logging**
- Enable error logging in PHP to capture script failures:
  ```php
  ini_set('log_errors', 1);
  ini_set('error_log', '/srv/mount/logs/error.log');
  ```
