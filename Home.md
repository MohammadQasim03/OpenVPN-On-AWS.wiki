# 📦 Implementation Guide

This guide outlines the full deployment process for setting up a secure OpenVPN server on an AWS EC2 instance running Ubuntu Server 22.04 LTS.

---

## 🖥️ 1. Launch EC2 Instance

- **Operating System**: Ubuntu 22.04 LTS
- **Instance Type**: t2.micro (Free Tier eligible)
- **Security Group Ports**:
  - `22` (TCP) – SSH access
  - `1194` (UDP) – OpenVPN traffic

---

## ⚙️ 2. Install OpenVPN & Easy-RSA

Update the system and install required packages:

```bash
sudo apt update
sudo apt install openvpn easy-rsa -y

🔐 3. Generate Keys & Certificates
Set up the Public Key Infrastructure (PKI):

bash
Copy
Edit
make-cadir ~/openvpn-ca
cd ~/openvpn-ca
source vars
./clean-all
./build-ca                 # Create Certificate Authority
./build-key-server server # Generate server certificate
./build-dh                # Generate Diffie-Hellman parameters
openvpn --genkey --secret keys/ta.key # TLS-auth key
./build-key client1       # Generate client certificate


📝 4. Configure OpenVPN Server
Edit the server configuration file at /etc/openvpn/server.conf:

conf
Copy
Edit
port 1194
proto udp
dev tun
ca ca.crt
cert server.crt
key server.key
dh dh.pem
tls-auth ta.key 0
cipher AES-256-CBC
persist-key
persist-tun
user nobody
group nogroup
status openvpn-status.log
log /var/log/openvpn.log
verb 3

🌐 5. Enable IP Forwarding & Set Up NAT
Enable IP forwarding:

bash
Copy
Edit
echo 'net.ipv4.ip_forward=1' | sudo tee -a /etc/sysctl.conf
sudo sysctl -p
Allow necessary ports in UFW:

bash
Copy
Edit
sudo ufw allow 1194/udp
sudo ufw allow OpenSSH
sudo ufw enable
Add NAT rules in /etc/ufw/before.rules (at the top of the file):

bash
Copy
Edit
*nat
:POSTROUTING ACCEPT [0:0]
-A POSTROUTING -s 10.8.0.0/8 -o eth0 -j MASQUERADE
COMMIT
Replace eth0 with your EC2 instance's network interface if different.



▶️ 6. Start & Enable OpenVPN Server
Start the service:

bash
Copy
Edit
sudo systemctl start openvpn@server
sudo systemctl enable openvpn@server
Check the status:

bash
Copy
Edit
sudo systemctl status openvpn@server
👤 7. Generate Client Configuration (.ovpn)
Navigate to the Easy-RSA key directory:

bash
Copy
Edit
cd ~/openvpn-ca/keys
Create the .ovpn client file:

bash
Copy
Edit
cat > client1.ovpn <<EOF
client
dev tun
proto udp
remote YOUR_EC2_PUBLIC_IP 1194
resolv-retry infinite
nobind
persist-key
persist-tun
remote-cert-tls server
cipher AES-256-CBC
verb 3
<ca>
$(cat ca.crt)
</ca>
<cert>
$(cat client1.crt)
</cert>
<key>
$(cat client1.key)
</key>
<tls-auth>
$(cat ta.key)
</tls-auth>
key-direction 1
EOF


---

## 📁 Wiki Page: `Testing-and-Results.md`

```markdown
# 🧪 Testing & Results

This page outlines the validation, performance, and security results after deploying the OpenVPN server on AWS EC2.

---

## ✅ Functional Testing

| Test Case                                 | Status |
|-------------------------------------------|--------|
| Connect using OpenVPN client GUI          | ✔️     |
| Ping EC2 internal and private IPs         | ✔️     |
| DNS resolution through VPN                | ✔️     |
| Wireshark traffic analysis (encrypted)    | ✔️     |

---

## 📊 Performance Metrics

| Metric             | Value       |
|--------------------|-------------|
| Latency (avg)      | 30–40ms     |
| Uptime             | 99.9%       |
| Max Concurrent Clients Tested | 3 |
| Encryption Verified| Yes (AES-256-CBC) |

---

## 🔐 Security Validation

- 🔍 **Port Scan (Nmap)**: Only ports 22 (SSH) and 1194 (UDP) are open.
- 🔒 **Encrypted Tunnel**: Confirmed via Wireshark packet inspection.
- 🔐 **Fail2Ban**: Enabled for SSH protection.
- 🔄 **Key-Based Auth**: Secure client identification.
- ⚠️ **No MFA yet**: Planned for future implementation.

---

# 🚀 Future Improvements

- 🔧 Deploy **OpenVPN Access Server** for admin UI.
- 🔄 Automate setup with **Terraform** or **CloudFormation**.
- 🧩 Integrate **LDAP/Active Directory** for authentication.
- 🔐 Enable **Multi-Factor Authentication (MFA)**.
- 📈 Add monitoring via **Prometheus & Grafana**.
- 🔁 Automate **certificate/key rotation** every 6–12 months.

---

# 📚 References

- 📘 [OpenVPN Community Docs](https://openvpn.net/community-resources/)
- 📘 [AWS EC2 Documentation](https://docs.aws.amazon.com/ec2/)
- 📘 [Easy-RSA GitHub](https://github.com/OpenVPN/easy-rsa)
- 📘 [Ubuntu Server Documentation](https://ubuntu.com/server/docs)

---

# 👨‍🎓 About the Author

**Mohammad Qasim Matloob**  
🎓 BSc (Hons) Cyber Security  
🏫 Buckinghamshire New University  

- 💼 GitHub: [MohammadQasim03](https://github.com/MohammadQasim03)  
- 🔗 LinkedIn: [linkedin.com/in/mohammad-matloob-b3a880253](https://www.linkedin.com/in/mohammad-matloob-b3a880253)  
- ✉️ Email: Qasimmatloob786@gmail.com  

> _This project was completed as part of a final year dissertation on secure remote access using cloud-based infrastructure._

---

![OpenVPN AWS Diagram](https://github.com/user-attachments/assets/1d42649b-6050-4a7e-878f-97bd718ab03b)


