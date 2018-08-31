Path for bash process in Windows 10 WSL (nodejs code):
```javascript
process.env.hasOwnProperty('PROCESSOR_ARCHITEW6432') 
  ? "C:\\Windows\\sysnative\\bash.exe" 
  : "C:\\Windows\\System32\\bash.exe";
```