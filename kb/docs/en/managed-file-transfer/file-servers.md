---
url: https://docs.workato.com/en/managed-file-transfer/file-servers.md
description: >-
  Set up the Workato MFT SFTP file server so external partners and systems can
  securely upload and download files in FileStorage over the SFTP protocol.
---

# File servers

Workato MFT file servers are managed endpoints hosted by Workato. External partners and systems connect to these servers to upload and download files securely.

File servers differ from the [SFTP](/en/connectors/sftp) and [FTP/FTPS](/en/connectors/ftp) connectors. Connectors let Workato act as a **client** and connect to external servers. File servers let external systems connect to Workato as a **host**. Refer to [SFTP server](#sftp-server) to store files in FileStorage over the SFTP protocol.

> **FILESTORAGE**
> 
> [Workato FileStorage](/en/features/filestorage/filestorage-connector) works with MFT file servers to manage the full file lifecycle. FileStorage automatically stores files for processing, archival, or distribution when they arrive at your SFTP server.

> **FILESTORAGE IS MOVING TO PROJECT-SCOPED BUCKETS**
> 
> Access control for FileStorage is transitioning from the environment level to the project level using bucket assets. Refer to [FileStorage bucket assets](/en/features/workato-filestorage#filestorage-bucket-assets) for more information.

> **FEATURE AVAILABILITY**
> 
> Workato MFT is available to customers on specific pricing plans. Refer to your pricing plan and contract to learn more about MFT availability.

## SFTP server

Workato's SFTP (SSH File Transfer Protocol) server supports secure, encrypted file transfer using the SSH protocol on port 22. SFTP encrypts all data in transit to protect both files and credentials from interception. Use it for external partner integrations and internet-facing file transfers.

Workato SFTP server allows you to:

- Provide secure upload and download endpoints for partners and legacy systems.
  
- Authenticate users with SSH keys (recommended) or passwords.
  
- Allow or block access by IP address, CIDR range, or country. Use this when your partner uses static IPs and you plan to block unauthorized attempts.
  
- Create isolated user accounts with folder-level access control.
  
- Monitor connections and file activity with [detailed logs](#server-logs).
  

### Set up an SFTP endpoint

Complete the following steps to enable SFTP server in your workspace:

1. Go to **Platform > File management > File server**.
   
2. Click **Set up identifier**.
   
3. Enter a unique workspace identifier in the **Identifier** field. This identifier must be unique within your Workato workspace and has a maximum length of 50 characters.
   
   Refer to [Change a workspace identifier](#change-a-workspace-identifier) to update the identifier later.
   
4. Click **Set up** to confirm and save your identifier.
   

The server is enabled immediately, and the connection details, including hostname and port, display on the page. Share these details and the [host keys](#share-host-keys-with-partners) for your data center with partners.

![Enabled SFTP server](/assets/sftp-server-enabled.BJGubBb6.png)_Enabled SFTP server_

### Create an SFTP account

You can create user accounts to grant external entities access to the SFTP server after the workspace identifier is configured. Each account has isolated access to the folders you specify.

Complete the following steps to create an SFTP account:

1. Go to **Platform > File management > File server > Accounts**.
   
   ![The Accounts page](/assets/create-account.C4ozPvaO.png)_The **Accounts** page_
   
2. Click **Create account**. The **Create an account** modal opens.
   
3. Enter a **Username** for the SFTP account. The username must be between 3 and 32 characters and only use alphanumeric characters. Workato automatically appends your workspace identifier to create the full username. For example: `name+workspace-identifier`.
   
   ![Create an account](/assets/create-account-modal.4QS5zsoq.png)_Create an account_
   
4. Use the **Authentication type** drop-down menu to select one or both authentication methods. Refer to the following tabs for configuration steps for each option:
   
   **Password**
   
   Enter a secure password in the **Enter a secure password** field.
   
   **SSH key**
   
   Click **\+ Add key** and paste a public key in OpenSSH format in the **SSH public keys** field. SFTP accounts support RSA, Ed25519, ECDSA, and DSA algorithms.
   
5. Use the **Root directory** drop-down to select a directory. Your selection becomes the user's home directory. Users can't navigate above this directory.
   
   > **POST-TRANSITION STEPS**
   > 
   > Access control for FileStorage is transitioning from the environment level to the project level using bucket assets. After the transition, you must select a target bucket where you have the permissions necessary for this step. Refer to [Bucket selection](/en/features/workato-filestorage#bucket-selection) for more information.
   
6. Use the **Permissions** drop-down menu to select a permission level for the account.
   
   Permission levels
   
   Configure the operations the account can perform using the following permissions levels:
   
   - **Read**: Users can view folders and download files.
   - **Create**: Users can upload files and create new directories.
   - **Modify**: Users can overwrite existing files or rename them.
   - **Delete**: Users can remove files and folders.
   
7. Optional. Use the **IP access list** to restrict access by IP or country. Click **\+ Add rule** to define access rules:
   
   - Set the **Action** field to **Allow** or **Block**
   - Use the **Filter by** field to choose **IP address** or **Country**.
   - Enter a **Value**, such as an IP address (192.168.1.1) or subnet (192.168.1.0/24) in CIDR (Classless Inter-Domain Routing) notation.
8. Click **Create** to save the account.
   

### Change a workspace identifier

Complete the following steps to change a workspace identifier:

1. Go to **Platform > File management > File server**.
   
2. Click the **Edit** icon next to an identifier. The **Edit identifier** modal displays.
   
   ![Click the Edit icon](/assets/edit-identifier.CC4M2Df9.png)_Click the **Edit** icon_
   
3. Enter a new **Identifier**, then click **Save**.
   

> **ACCOUNTS MUST RECONNECT**
> 
> Changing your identifier disables any accounts connected to the server. Accounts must reconnect using the new identifier.

### Share host keys with partners

SFTP clients check the server's host key to confirm they connected to the correct server. Each SFTP server has Ed25519, RSA, and ECDSA host keys, which use the `ssh-ed25519`, `rsa-sha2-512`, and `ecdsa-sha2-nistp384` host key algorithms. Share all three for your data center with partners, because the partner's client determines which key the connection uses.

Partners can use the host keys in one of the following ways:

- Compare the fingerprint their client displays with a fingerprint in the table when the client asks them to confirm the server. Older clients display MD5 fingerprints only.
  
- Add the `known_hosts` lines to their client before the first connection to skip the confirmation prompt.
  

`ssh-rsa` is the name of both the RSA key type and an older algorithm that uses SHA-1. The RSA `known_hosts` line starts with `ssh-rsa` because that's the key type. The server uses the key with `rsa-sha2-512`, not the SHA-1 algorithm.

Workato notifies customers by email before a planned host key rotation.

**US**

Hostname: `sftp.workato.com`

| Host key algorithm | SHA256 fingerprint | MD5 fingerprint |
| --- | --- | --- |
| `ssh-ed25519` | `SHA256:YcjBvK89NgBNKNKWYlgGCXmTj3Op6xRIdOOkpBmDbek` | `MD5:7d:e9:f1:e5:8c:eb:28:24:f2:ee:e8:c8:79:25:80:70` |
| `rsa-sha2-512` | `SHA256:LKfQTng/zbe2dR6ykWFU4IlBikfGx6kAuLnEHgQW/kU` | `MD5:b5:b4:a2:a5:99:59:71:4d:25:51:12:1e:47:f5:f0:13` |
| `ecdsa-sha2-nistp384` | `SHA256:jGqmzZvSvWVnwspQD6f0rAUMu99niA1vKD5Lc0Rp3Pw` | `MD5:ed:a5:c8:04:85:7c:00:7c:b8:b6:c3:03:7a:f2:e9:34` |

`known_hosts` lines:

```
sftp.workato.com ssh-ed25519 AAAAC3NzaC1lZDI1NTE5AAAAINDGadDZ7jGCdaceXEAM8wMGcF2BSc++4oHyP5RI9NMN
sftp.workato.com ssh-rsa AAAAB3NzaC1yc2EAAAADAQABAAABAQDgMi9+xisYlEoWpjRXlvCVRHJ74ewrurEjN3/cBTDuNne+fWxWOuafU5Pnhem+al3dY+hziCr/oVZU0f8GG6dMOMZiD5WjiqYbUWj9EJfprv0AAaQxURGRWytoVo8Ji3L4JcPwOI0yiONpgPI45E7R702Iuxod3gAtd42+prT/RJ46RWekbTjy/wznSe6LjowZyBG8uPRlYGXuCzCCTaMyxLZwLkD/82NG2I33boJi4n67XLS/bMAYdh/IrJv/JlvgzY6Rcy24J3x2J5ZItW8TTwFmIJxYTKfpjnQwbd6y8NozbkEpQ/dm78Gw+n0t51y/JrW8HtoLyKSIwfxZCy+f
sftp.workato.com ecdsa-sha2-nistp384 AAAAE2VjZHNhLXNoYTItbmlzdHAzODQAAAAIbmlzdHAzODQAAABhBNqQVb/GGu1WeX8CqNvSXhHKA8M/aqDoK80ADisa7Nh7muCL5bXulZACC9G9gfvqE/vI7Z/vhq5ApX6F9Y36Qcg1GYJE0EqrmP1Z7Xe0FbGfz9/pnJ/j4bGA730PI8U+lA==
```

**EU**

Hostname: `sftp.eu.workato.com`

| Host key algorithm | SHA256 fingerprint | MD5 fingerprint |
| --- | --- | --- |
| `ssh-ed25519` | `SHA256:MphE6EhKOiQGBPPciFmC8ua731ZuKAYrsv3FKKHBABg` | `MD5:34:d9:62:31:b0:35:a4:52:c0:d7:e3:5e:f2:d1:2a:a0` |
| `rsa-sha2-512` | `SHA256:LAw+HKe09XD/SHzGfDAHRrprA28o/pMkGNgRrWhav7g` | `MD5:85:81:64:87:e4:82:2f:bd:5d:47:3d:aa:8f:8c:91:6e` |
| `ecdsa-sha2-nistp384` | `SHA256:U1330NuggWNJBVz8Q07lsvhOZpl9bNI/szLQGKCk/ag` | `MD5:83:78:87:c9:af:4d:f7:09:29:1e:99:c4:39:a3:4b:1a` |

`known_hosts` lines:

```
sftp.eu.workato.com ssh-ed25519 AAAAC3NzaC1lZDI1NTE5AAAAIO/qNeDwTepiS9DM9QfUFmak7UYc703x3nVNyx7pbH9x
sftp.eu.workato.com ssh-rsa AAAAB3NzaC1yc2EAAAADAQABAAABAQDZvcb4PloAQVQnOF6CFRm+fzRug+XPQOXGjllrkdgKskFWNxnIJgVcCDUrmhaFFRbcBpgdNIdF02hE9kO1SvAzcbGAB5uYqHVZu0GLJTBzfn6Y2gaJXKLM8doOSjCh0HjggXRZ+st+9H6TCjKi3sNXg/rKJJgRhCHyau7ptvgKXU7LhRXYT8yaKL/12UN9XW4dqiG1M7rQTtAWBHo0hFL7xdRlxODHnXYpkQh+oj8mrR3PnOJUyxI+9O7sjwAMwID7e6mT0GiL8e5FpziAn7q6w4W9dB09gd1ag0XonGFWBoT37m47ndascf0jCYQcuMWXfSNO9ZciQmCyCcCBZVO3
sftp.eu.workato.com ecdsa-sha2-nistp384 AAAAE2VjZHNhLXNoYTItbmlzdHAzODQAAAAIbmlzdHAzODQAAABhBEZKbpnf+/iCCcLy1k5P9jQ1o9G7DVttXjITfEN9O8Jfo8+ThHBo7zSuyHoAg3Gpb3J2jMRRuP5fmRBpe3UXxxLxB2EKof17QHjeaot8TVKzwxWNQ2JOCc0HbQ1N+MO9QA==
```

**JP**

Hostname: `sftp.jp.workato.com`

| Host key algorithm | SHA256 fingerprint | MD5 fingerprint |
| --- | --- | --- |
| `ssh-ed25519` | `SHA256:nppUG9jXIQ75oWwCdOh7dOjwPm32dwW84OkNCctWg0Q` | `MD5:5c:58:f9:b5:62:ed:6c:1f:95:ab:f1:87:26:2a:55:d6` |
| `rsa-sha2-512` | `SHA256:V0oC7opqFx9/85WzM+AXvjBKPoNye8ADT4yzf2duq7s` | `MD5:8f:fc:62:23:f3:f5:4d:19:4f:8a:90:cc:1d:7a:ec:64` |
| `ecdsa-sha2-nistp384` | `SHA256:d6WGU6XEDBqS9hOGeakhKYW0sTvXnGm2pl7BvETYKUI` | `MD5:07:ac:24:36:67:1b:7d:94:51:f2:c4:9b:a9:6b:9f:f9` |

`known_hosts` lines:

```
sftp.jp.workato.com ssh-ed25519 AAAAC3NzaC1lZDI1NTE5AAAAILARBoafkW8jqeZqrrKEIiqLdPqWyfzMgqNvyk9xhxES
sftp.jp.workato.com ssh-rsa AAAAB3NzaC1yc2EAAAADAQABAAABAQC+rhFVezj/PDkAdn3+aBM4JK0ZYeOa1ME+TdPYuvLPs70ZS1gI83qeoRCWXV5Zm7LcFTipQVpYU9pKGOifrVHeWhabq1GegBz2KPbpfdk4FJqND+ofSsyrctiqgpKqNEN7YKEKmjKJm9uehCltIdHCB1PfURSJPz67Y1wmlGpYWmFzXVD5AiuGuezLmLBpbLbhelXE03NVf6gbZf03uuPTNV5xbmQAKdNonLuwEangUKxdLQRXN+LMFjrgd1P7q8xj0AT0AtOGEL69Dy6bkgM2ZRr0+BhimfA5szGeLcJWtG3lH+l6Y5v9Ibb9sf6xoICSkB/RYK4C02pAtfuZVqJv
sftp.jp.workato.com ecdsa-sha2-nistp384 AAAAE2VjZHNhLXNoYTItbmlzdHAzODQAAAAIbmlzdHAzODQAAABhBDwBKkwWsPuWV44n3/LkcPSwXKU7RcYtrwBcRPcFEV6/2d7CTErVNMHr4Qn3D97CZtsOzIOdPKiOKLunrHOY5WtWbjXZ8TfL2Q2QA9nOqDcxCb10ofk5gwlym5hMhlS6Eg==
```

**SG**

Hostname: `sftp.sg.workato.com`

| Host key algorithm | SHA256 fingerprint | MD5 fingerprint |
| --- | --- | --- |
| `ssh-ed25519` | `SHA256:ExV4levN21ecf3Y0M8fPQSI6M0omDkP/dhY26PCErm8` | `MD5:d0:c2:24:a2:7f:cf:ed:d1:e3:86:2b:ec:f2:da:b1:0b` |
| `rsa-sha2-512` | `SHA256:Sbopgmyv7iwWi5zU81H6Ma16NDt6WVDMMCazBirSLws` | `MD5:ac:ad:9d:9f:88:12:19:62:ac:f2:f8:10:7e:57:be:c4` |
| `ecdsa-sha2-nistp384` | `SHA256:2X9Fmh7op1DbpUlu+METQnU0hnln4U/FLUwHUYBXR9Y` | `MD5:bd:b9:61:fe:15:0d:9c:34:a6:9c:2a:e8:b7:40:2e:2d` |

`known_hosts` lines:

```
sftp.sg.workato.com ssh-ed25519 AAAAC3NzaC1lZDI1NTE5AAAAIFHZbV0EHk5hSfCKUTW2DCyby/JPcn6mneSL/aiSgnZA
sftp.sg.workato.com ssh-rsa AAAAB3NzaC1yc2EAAAADAQABAAABAQCmrgJYwjBvJB1e2+PyFEYK2Wk52mY0sNF6embQW4oeeKZ6UJ53cOAohlt5OMPfAj6937Aix+/mDIzMGX4kuiKqKRIjgzDhwifO7GzHUcI/QipGGepuF79LGq0HYTweh5KJ7Qhl4cbliXI8hmTnbLUkhgopBihbtPWNCL13k7UvcObH2PLblz2XbHwAG92ZVzuWVnli1Mn81uCRlN8L78U9eu5VywCL+g3OaYFKJiZLJCmdD1QMvi4zmaN7Y+r5JpBhBWqiSGl837lEpnQgnpxse6ZNCCaFLZI0p4GQWbmv5A4UmGJhpjsS5xrTVQg8q0QlDRCrkHAa3nXkErGEWaK/
sftp.sg.workato.com ecdsa-sha2-nistp384 AAAAE2VjZHNhLXNoYTItbmlzdHAzODQAAAAIbmlzdHAzODQAAABhBGGRno6TWzAF8cbfdKUbBL59rsmFuDps1OD7wrs0vXLMdqg5oeReRCAwTMgBUjrr4WO7yzI8ZKW059QRiqx93SFJxxh6C56C8yhCy5Eis2aQldM+IbHgcxrQ3wxvs9F5Rw==
```

**AU**

Hostname: `sftp.au.workato.com`

| Host key algorithm | SHA256 fingerprint | MD5 fingerprint |
| --- | --- | --- |
| `ssh-ed25519` | `SHA256:WRGxpv8Vucz4rKtGyYX+Z2WgfK9VxWvc9z+Df0nNby8` | `MD5:dd:6b:2a:e2:b7:9b:ad:66:f9:ef:2c:f6:e8:c7:b5:95` |
| `rsa-sha2-512` | `SHA256:LQSCtyDTEkq04nnud9loxLIA5jwj9TmbHK9LEB5x7f0` | `MD5:e7:4b:52:79:81:87:6f:cb:4d:ae:2b:84:e8:2f:a7:03` |
| `ecdsa-sha2-nistp384` | `SHA256:KuekWn6yHp1AT8SfRhQD1zyJPt3P0txxd6Eu9NBxAFw` | `MD5:b3:c7:4c:04:aa:d8:81:9b:82:cf:7d:b0:76:b6:e0:ac` |

`known_hosts` lines:

```
sftp.au.workato.com ssh-ed25519 AAAAC3NzaC1lZDI1NTE5AAAAIPiNZ+Pra1u9ouFgmFE5NCE9+SCA2nBU+ZpgtxC4VxR6
sftp.au.workato.com ssh-rsa AAAAB3NzaC1yc2EAAAADAQABAAABAQDOFlaQf04rpiXumrM4cXiy16TRhZLqqgnyNvYE+Y/B6707DVXIA8wb9lmnQPb/oL5125cH3ZI0F8Ds/C2XqyNb7yvt6wBtaH7/K+K8V5n1hXwSAvODby3h8pg9ImAipz0CH1WJB9S/hZgQckXuZnG0wPKcAmb20lkVPxg9ab3AS1WL7R5aCv37GjVy9s7f9vm9AYpQx8PZobsOWhls4vS+Pbg3u63S9Ya4EQSbhbYgVzeO5FdvXuWWFG6jzO3XPkEpiNc3Tv4PdS5Xo+dIMkA9X/4D8wCdWa67pkCyOSCIKBuTEOJWVvxGZroIfbZTg0aV1tuXK+02InC3Z7vL5sBh
sftp.au.workato.com ecdsa-sha2-nistp384 AAAAE2VjZHNhLXNoYTItbmlzdHAzODQAAAAIbmlzdHAzODQAAABhBLmQZ7lk6xUJccYMWydNOPZ4egNlp6FR5CnoeesacmERMIq5Tj+duTx14rqqwZv7FQ0pwyFkctK9SMq1M/7gol/4q6pQHKtXfenzJHorLqsNqErfhuQd8xTClSU/QJIamA==
```

**IL**

Hostname: `sftp.il.workato.com`

| Host key algorithm | SHA256 fingerprint | MD5 fingerprint |
| --- | --- | --- |
| `ssh-ed25519` | `SHA256:pFGG6AMIk1Gz+TFI88oQL1wb/557p1PTfeAmtsS1Z04` | `MD5:81:4b:6d:cf:d6:bb:ba:ae:ba:1e:f1:4b:7e:8b:f8:4c` |
| `rsa-sha2-512` | `SHA256:hz2k/Udmm7NVrYvDytqBUbz7kYVXgg5p7AdJJl0PRZA` | `MD5:13:1d:d7:4c:f3:ed:8e:90:a9:9f:54:21:10:77:09:fb` |
| `ecdsa-sha2-nistp384` | `SHA256:ztyvLxQHQwYkqCHIxkX32/HI1PMGbMih+IgZ9P+SdWI` | `MD5:e1:f0:54:71:c6:43:3c:31:f4:23:a4:6b:52:0f:b5:2a` |

`known_hosts` lines:

```
sftp.il.workato.com ssh-ed25519 AAAAC3NzaC1lZDI1NTE5AAAAIKXLiLIUbmm7pb4RwsVBmMHvvdY04d+SGRUVx5FXHwlb
sftp.il.workato.com ssh-rsa AAAAB3NzaC1yc2EAAAADAQABAAABAQC4aVrnOSsGNZcFIU2R5XNrCwah9XgtnOfhuiheuK5gjksf9PHpvH4jRdH72IqXvargw0ZMH88C4JexEWytlzR6H7YyzovbyMvFWF1dv6LEUabjt6F9DJ5D0LNw+C5bBsgx2zerYbe//Wy276lTVQ0LwQfTFPsw5Y4bct3Z72xX0awJFX1yRn/UGWopU9xOICeG0V0NP+bIYkKwQvZaRj5AGGyQmyac2U1KCpq9vD6b/BkL4EHAtIOxPIo81poAl/bQ7VP+yvSG79l2ARDsksYFXulgmgaE0vwSbEj7f6DWWJ/7hyaBK/muGUz9oMII3Wp6+IQ9tDs698ltxuGI6Yjd
sftp.il.workato.com ecdsa-sha2-nistp384 AAAAE2VjZHNhLXNoYTItbmlzdHAzODQAAAAIbmlzdHAzODQAAABhBOydffOiChA0tDckeVWEcFTq0STKYCQ2gRp2+NFqE8saAQGuYOFLBLbEPrnfAL7XqmP6KNA+I2Uw+eHy95OtcD+c7mGYd0orRGfcVgmmoJE6zqEfSgT4dR4Dp+b8325Xgw==
```

**KR**

Hostname: `sftp.kr.workato.com`

| Host key algorithm | SHA256 fingerprint | MD5 fingerprint |
| --- | --- | --- |
| `ssh-ed25519` | `SHA256:thS2SkMou5mnRr45olRXB9rHUBDvUawmeeleYkwjwFo` | `MD5:b5:e2:35:9f:48:77:be:2f:aa:84:60:1c:6e:1f:13:f1` |
| `rsa-sha2-512` | `SHA256:CyQbXN4ToFvLWQ8RMYKUPZxwjgKYq5ncCSrgfnJrDxk` | `MD5:46:f4:73:3a:04:cb:19:1d:e3:d3:82:84:52:53:f4:0f` |
| `ecdsa-sha2-nistp384` | `SHA256:ap6qr2yODvSZySuqYR+bicC75aBBWhDAEZOQ4d4MEwc` | `MD5:05:ff:40:2f:8b:18:65:88:83:1d:07:a7:3e:8b:07:e6` |

`known_hosts` lines:

```
sftp.kr.workato.com ssh-ed25519 AAAAC3NzaC1lZDI1NTE5AAAAILfaFrtJfNXnZiEeNYH2uwCxoLRFFbuAqryzDFz4XUgF
sftp.kr.workato.com ssh-rsa AAAAB3NzaC1yc2EAAAADAQABAAABAQDWQBm/2/TM85+GykL1EuJ2gRX7PfnaBABgI8a/D0i8dhFGHnXNM7CxtnVqiH64ffL2yONtEqdtRWI3CETPhb77tbFLTFZFhU1N6VkMEtwdAWu6INpDIPK+guoIAlFNNGbxhjTXwcoEjtmyXfL1hHWtZt6bUV6fsWwh1WHFyb5j6X7OuS6u+DfTWp1/CRGHFT8GYOcmfRCi7/wqW/P7NO7ZqWYOnTHCnFtM2i42VR0Bws3N+b4xw45ym7DHjL7fAIXKRnWfhS7jsctama0+cw3Xxjw0UtQNFP1Oee49Uml9dWbMzkb6x8B/CXUtKGI3N2POLWqultXEM3xJOKPn3baz
sftp.kr.workato.com ecdsa-sha2-nistp384 AAAAE2VjZHNhLXNoYTItbmlzdHAzODQAAAAIbmlzdHAzODQAAABhBMTvI+kRsn0b0WntjCXfZ4fPJrND8ZObfHc2pqiUuEqwYrylBFVXyO5FePpiPDPWdv0Qgv4diLYY7uEeIjF689Ga4/ER1kjUZufFsrQbm02ZA90R71LeGBCluBFfQRMykg==
```

**UK**

Hostname: `sftp.uk.workato.com`

| Host key algorithm | SHA256 fingerprint | MD5 fingerprint |
| --- | --- | --- |
| `ssh-ed25519` | `SHA256:bq6TBPLI2y730OLIcg73QOlcMJDS14ABnVI9/h2pBxI` | `MD5:cb:fb:5e:cd:2b:3a:49:c8:88:87:b8:a6:72:f6:e8:27` |
| `rsa-sha2-512` | `SHA256:EBqpXYk0uBOOm+TPohRFa+3JkUATx7wdgn/CkGJ2bIU` | `MD5:99:35:6d:cd:7b:cc:59:0c:b4:37:ec:85:f3:7c:1e:41` |
| `ecdsa-sha2-nistp384` | `SHA256:7nSrHh4Qxazl5d7tDAXPRuk6GIoCzHpPYiEfJPeW9VE` | `MD5:59:f6:3b:39:45:05:4d:87:c3:54:64:79:89:d8:aa:23` |

`known_hosts` lines:

```
sftp.uk.workato.com ssh-ed25519 AAAAC3NzaC1lZDI1NTE5AAAAIMX8548a/bi14FhP6BcK4sSqydZufdoQZgF7mfPoG3AA
sftp.uk.workato.com ssh-rsa AAAAB3NzaC1yc2EAAAADAQABAAABAQCxT61yFZsi5DvpCracbQem2BRFYP5mgS5T0T7XV60aeW4z7vJoKlv197dchnB2227hIdWYw/PLPcpWo6YRE6ZPAYTN+Hm5KaY7dMnm1INtW4JmKOTvv5pAAcdeb5ndColFF6USxO78VqdNr/iWHvMyVuuRsEwYyOMBBslC8qBcuPpU1qTq6/Nr1d0gY0hMnWS/7FM3L6DJDVsYTUwqp9hAv1/pSVnd/TFTeI0ZHPZyu0CByzsLnyg42a+pS8MfG8bMOtm32GZSa0W47vXq6jOzxvCz1SeVBwsnd12b+LWJcgYzPphdFxE3m1bTAYQ8vj+G2QLGxhuPlyWdvurVnBRv
sftp.uk.workato.com ecdsa-sha2-nistp384 AAAAE2VjZHNhLXNoYTItbmlzdHAzODQAAAAIbmlzdHAzODQAAABhBGuLclmAMmisSC0a0vFZ5KbkSXXT+xsw59StWw9XjKggsRdMdWngriLOCZkJgjjUynyJLkQWVEpHkmMtV2YinudK8+2PmuDV3jiOhXZJHVxzJVmIkSOg6vST+NYole3nPQ==
```

**Self-service**

Hostname: `sftp.trial.workato.com`

| Host key algorithm | SHA256 fingerprint | MD5 fingerprint |
| --- | --- | --- |
| `ssh-ed25519` | `SHA256:j70zWepgkrVSt0Vso5UNoUw8Pm/vIwlv6ICfBfpoc64` | `MD5:aa:00:e6:15:be:36:66:2c:26:2f:89:2f:a6:35:a2:49` |
| `rsa-sha2-512` | `SHA256:0/qEckfluLzjmBkBmIG5RqtVvZqPaumFXWi10BYaaIU` | `MD5:5f:12:0b:3b:fc:f5:71:55:8c:64:93:17:77:59:d9:79` |
| `ecdsa-sha2-nistp384` | `SHA256:DFewWb1UwO+KpH6ooYAhy0rztLCGTwLZmC2HXPH5J+M` | `MD5:fa:d5:75:59:75:e2:d4:5d:41:c1:3a:cb:0e:7c:85:52` |

`known_hosts` lines:

```
sftp.trial.workato.com ssh-ed25519 AAAAC3NzaC1lZDI1NTE5AAAAIOyZg6up5/F4T+gpM5fxcpwP68iqD4FjW7Xt68wzOsEn
sftp.trial.workato.com ssh-rsa AAAAB3NzaC1yc2EAAAADAQABAAABAQDOBYDo39q/j/nD0dPQk2dsZruVA3PuIYjvS7lE7KfNIKZVRSexiWH+8/6TaJpxqre5nPTK1VfMhTsHAHNnmQLr1k1InafZOcNaVoKZV/9mNCaDKUmBZI7Ritl82KmdocDLxPCboOf9sWk+HeOVIpCTegAeiPRsrMciKbaWdOMybvjUrXXP2SdElf6nzt5towZR+w5licbcIYkhWVi5PhRI/ZxSrokbEgBjoutbkX7QvoYdtGnFarJwPU09bUZRUPNPxpZtTFlZm+4Dr1+PsldelYG3BT3RYV2ujECF89WpC79ph8ON3SW16jvFhBK1DJcfRBFZCd/t0CneoVUHuQsH
sftp.trial.workato.com ecdsa-sha2-nistp384 AAAAE2VjZHNhLXNoYTItbmlzdHAzODQAAAAIbmlzdHAzODQAAABhBEdjS361Y8Iy1EFfmtbzEG4mJNQUKNAhQrKwAmXvhTuDrodxV1jzF9G5EI0Wxz7YlHSrO+XlwNpg3DwLtSicoaylFYA6xUo1Fmpcr8Q54rw70AVRSXJsyka+CrwiJTCbxw==
```

## Server logs

Workato's logging service captures detailed information for every server activity in **Tools > Logs**. Use these logs to view successful and failed connections, track file uploads and downloads, and troubleshoot errors across file transfers.

![Server logs](/assets/server-logs.Ba7BUF6d.png)_Server logs_

Workato logs the following event types:

| Event type | Cause |
| --- | --- |
| `sftp.authentication.success` | A user signs in. |
| `sftp.authentication.failed` | A sign-in attempt is rejected. |
| `sftp.session.disconnected` | A session ends. |
| `sftp.file.uploaded` | A client closes an uploaded file normally. |
| `sftp.file.downloaded` | A client closes a downloaded file normally. |
| `sftp.file.deleted` | A file is deleted. |
| `sftp.file.operation_failed` | A session ends abruptly mid-transfer, or an operation fails because of access issues. |

The contents of the **Data** JSON vary depending on the event. The following example defines commonly included fields:

```json
{
  event_type: "sftp.file.downloaded",
  timestamp: "2026-07-28T20:15:57.326396973Z",
  user_id: 48141,
  account_id: "53f60e7a-f29e-46fe-9f41-1c3bf66136ff",
  account_username: "JadeLee+prod",
  session_id: "019faa5e-a1c2-7a19-aefe-3bbf79a05dd4",
  file_name: "bank_report_14362.txt",
  file_path: "/incoming/bank_report_14362.txt",
  byte_range_start: 0,
  byte_range_end: 5172220,
  download_duration_seconds: 0.81006177
}
```

Which fields an event includes depends on its event type. The following table describes fields that can appear in SFTP events:

| Field | Description |
| --- | --- |
| `event_type` | The type of event, such as `sftp.file.downloaded`, `sftp.authentication.success`, or `sftp.session.disconnected`. |
| `timestamp` | The date and time when the event occurred. |
| `user_id` | The ID of the user associated with the SFTP account. |
| `account_id` | The ID of the SFTP account. |
| `account_username` | The account username used to authenticate. |
| `authentication_method` | The method used to sign in, such as `password` or `public_key`. |
| `ip_address` | The IP address the connection originated from. This field only exists for events related to authentication and connection. |
| `session_id` | The ID of the SFTP connection. |
| `file_name` | The name of the file. |
| `file_path` | The full path of the file on the SFTP server. |
| `byte_range_start` | The starting byte offset of the file operation. |
| `byte_range_end` | The ending byte offset of the file operation. |
| `download_duration_seconds` | The duration of the download in seconds. This field only exists for `sftp.file.downloaded` events. |
| `upload_duration_seconds` | The duration of the upload in seconds. This field only exists for `sftp.file.uploaded` events. |
| `operation` | The file operation that failed, such as `upload` or `delete`. This field only exists for `sftp.file.operation_failed` events. |
| `error_code` | A code that identifies the error. This field only exists for `sftp.authentication.failed` and `sftp.file.operation_failed` events. |
| `reason_code` | The reason the event failed, such as `invalid_password`, `public_key_rejected`, or `file_not_found`. This field only exists for `sftp.authentication.failed` and `sftp.file.operation_failed` events. |
| `failure_reason` | A description of why authentication failed. This field only exists for `sftp.authentication.failed` events. |
| `error_message` | A description of why the file operation failed. This field only exists for `sftp.file.operation_failed` events. |
| `operation_duration_seconds` | How long the failed operation ran before it failed, in seconds. This field only exists for `sftp.file.operation_failed` events. |
| `session_duration_seconds` | The length of the session in seconds. This field only exists for `sftp.session.disconnected` events. |

Configure [audit log streaming](/en/features/activity-audit-log-streaming) for **Workato log events** to stream these events to an external destination.

Use the following filters to locate specific logs:

- **Period**: Select a preset such as `Last 30 days` or define a custom date range.
  
- **Log type**: Select `SFTP server` to view logs related to MFT file server activity.
  
- **Log level**: Select `INFO` to view successful events or `ERROR` to investigate failures.
  

## Activity audit log

The [activity audit log](/en/features/activity-audit-log-view) records changes that users make to SFTP accounts and the workspace identifier. Select **File storage** in the **Asset** filter to show SFTP server events.

| Event | Description |
| --- | --- |
| External user `<username>` was created, updated, or deleted | A user created, updated, or deleted an SFTP account. |
| SFTP identifier `<identifier>` was created or updated | A user set up or changed the workspace identifier. |

Each event includes the **Request IP address** and **Request User-Agent** of the user who made the change. Events for SFTP accounts also include the **External user ID** and **Username**.

Configure [audit log streaming](/en/features/activity-audit-log-streaming) for **User activity** to stream these events to an external destination.
