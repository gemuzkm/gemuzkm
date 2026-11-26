# Maksim Kerus

Lead Linux Systems Engineer · DevOps · Minsk, Belarus

[LinkedIn](https://www.linkedin.com/in/maksim-kerus-119b8010a/) · maxim.kerus@gmail.com

## About

Infrastructure engineer with 14 years of Linux administration for compute-intensive engineering workloads. I led an on-premises data center project on the owner side (specification, procurement, contractor acceptance, commissioning) and now run it in production: a RED Virtualization (oVirt) cluster, Huawei OceanStor SAN, a tape library, backups and Zabbix monitoring. I automate servers and engineering workstations with Ansible and Bash.

Since 2017 I have been running my own WordPress projects on Debian VPS behind Cloudflare and publishing open-source plugins with CI/CD in GitHub Actions.

Currently learning: Kubernetes, Terraform, Prometheus, Grafana, Python.

## Skills

| Area | Tools |
| --- | --- |
| Linux | RHEL 6/7/8, RED OS 8, SLES, Debian 12/13 — networking, storage, performance tuning, iptables, firewalld |
| Automation and IaC | Ansible (roles, playbooks), Bash, Git |
| CI/CD and containers | GitHub Actions, Docker, Docker Compose |
| Virtualization and storage | oVirt / RED Virtualization, Huawei OceanStor, Fibre Channel, multipath, NFS |
| Backup and recovery | Cyber Backup (Cyberprotect), tape libraries, restore testing |
| Monitoring and logging | Zabbix 7 (custom SNMP templates, LLD), Graylog |
| Web infrastructure | Nginx, Apache, PHP, WordPress, Cloudflare (WAF, Workers, Turnstile), Redis |
| Development | Java (Spring Boot, REST, JPA), PHP; AI-assisted development (Claude Code) |

## Selected projects

| Project | Description |
| --- | --- |
| [smart-categories-grid](https://github.com/gemuzkm/smart-categories-grid) | WordPress block and shortcode for responsive category grids; server-side rendering, cache invalidation, updates from GitHub releases |
| [multi-level-category-menu](https://github.com/gemuzkm/multi-level-category-menu) | Cache- and CDN-friendly cascading category dropdowns for WordPress, served from static files |
| [PDF-lazy-loader](https://github.com/gemuzkm/PDF-lazy-loader) | Click-to-load facade for embedded PDFs with optional Cloudflare Turnstile verification |
| [zabbix-hdd-smart-linux](https://github.com/gemuzkm/zabbix-hdd-smart-linux) | Zabbix template and scripts for disk SMART monitoring with low-level discovery |
| [dkms_SnapAPI_Module_1.0.7_RHEL_6.10](https://github.com/gemuzkm/dkms_SnapAPI_Module_1.0.7_RHEL_6.10) | Patched SnapAPI kernel module for backup agents on RHEL 6.10, built with DKMS |
| [diplom-rest-c51](https://github.com/gemuzkm/diplom-rest-c51) | Spring Boot REST API with Docker Compose, Flyway and Swagger (TeachMeSkills final project) |

All three WordPress plugins use GitHub Actions: PHP syntax checks across several PHP versions, asset builds and tagged releases.
