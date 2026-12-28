# Lab 08 – Web Servers and DNS

## Objective
Host two websites, resolve their names with a DNS server, and link the pages to each other.

## Topology
1 switch (2950-24), 3 servers and 2 PCs.

| Device | Switch port | IP address |
|---|---|---|
| PC1 | Fa0/1 | 10.0.0.4 |
| PC2 | Fa0/2 | 10.0.0.5 |
| DNS server | Fa0/3 | 10.0.0.3 |
| www.ul.edu.lb | Fa0/4 | 10.0.0.2 |
| webmail.ul.edu.lb | Fa0/5 | 10.0.0.1 |

All devices use 10.0.0.3 as their DNS server.

## DNS Records (A records)
| Name | Address |
|---|---|
| webmail.ul.edu.lb | 10.0.0.1 |
| www.ul.edu.lb | 10.0.0.2 |
| dns | 10.0.0.3 |
| pc1 | 10.0.0.4 |
| pc2 | 10.0.0.5 |

## Web Pages (index.html)

www.ul.edu.lb:
```
<html>
<head></head>
<body>
<h1>Welcome to www.ul.edu.lb</h1>
<a href="http://webmail.ul.edu.lb">Go to Webmail</a>
</body>
</html>
```
webmail.ul.edu.lb:
```
<html>
<head></head>
<body>
<h1>Welcome to webmail.ul.edu.lb</h1>
<a href="http://www.ul.edu.lb">Go to the main website</a>
</body>
</html>
```
## Results
- Both websites open by name from PC1 and PC2.
- Each page links to the other.
