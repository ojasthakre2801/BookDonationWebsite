# Deployment & Configuration Guide

## Local Development Setup

### System Requirements
- **Node.js**: v14.0 or higher
- **npm**: v6.0 or higher
- **RAM**: 512 MB minimum
- **Disk Space**: 100 MB for project + dependencies

### Installation

1. **Download Node.js**
   - Visit: https://nodejs.org/
   - Download LTS version
   - Run installer and accept defaults

2. **Verify Installation**
   ```bash
   node --version    # Should show v14.0 or higher
   npm --version     # Should show v6.0 or higher
   ```

3. **Install Project Dependencies**
   ```bash
   cd "Book Website"
   npm install
   ```

### Running the Development Server

```bash
npm start
```

Server will run on: `http://localhost:3000`

---

## Production Considerations

### Before Deploying to Production

1. **Security**
   - [ ] Enable HTTPS/SSL
   - [ ] Set up environment variables
   - [ ] Implement rate limiting
   - [ ] Add authentication
   - [ ] Use password hashing

2. **Database**
   - [ ] Migrate to MongoDB or PostgreSQL
   - [ ] Set up backups
   - [ ] Add database indexing
   - [ ] Implement query optimization

3. **Performance**
   - [ ] Enable caching
   - [ ] Minify CSS and JavaScript
   - [ ] Use CDN for assets
   - [ ] Implement compression

4. **Monitoring**
   - [ ] Set up error logging
   - [ ] Monitor server performance
   - [ ] Track API response times
   - [ ] Monitor storage usage

### Environment Variables

Create a `.env` file:

```
NODE_ENV=production
PORT=3000
DATABASE_URL=mongodb://your_db_url
CORS_ORIGIN=https://yourdomain.com
```

Load in server:

```javascript
require('dotenv').config();
const PORT = process.env.PORT || 3000;
```

---

## Deployment Platforms

### Heroku

1. **Install Heroku CLI**
   ```bash
   npm install -g heroku
   ```

2. **Create Procfile**
   ```
   web: node server/server.js
   ```

3. **Deploy**
   ```bash
   heroku create bookdonate-app
   git push heroku main
   heroku open
   ```

### Vercel (Frontend Only)

1. **Build Frontend**
   ```bash
   cd public
   npm install -g vercel
   vercel
   ```

### AWS/Azure/Google Cloud

1. **Create Virtual Machine**
2. **Install Node.js**
3. **Clone Repository**
4. **Install Dependencies**
5. **Run with PM2**
   ```bash
   npm install -g pm2
   pm2 start server/server.js
   pm2 save
   ```

---

## Database Migration (Optional)

### From JSON to MongoDB

1. **Install MongoDB Driver**
   ```bash
   npm install mongodb
   ```

2. **Create Database Connection**
   ```javascript
   const { MongoClient } = require('mongodb');
   
   const client = new MongoClient('mongodb://localhost:27017');
   const db = client.db('bookdonate');
   const usersCollection = db.collection('users');
   const booksCollection = db.collection('books');
   ```

3. **Update API Routes**
   ```javascript
   // Replace file operations with database queries
   // Example:
   app.post('/api/register', async (req, res) => {
     const user = await usersCollection.insertOne(req.body);
     res.json(user);
   });
   ```

---

## Performance Optimization

### Caching

```javascript
const cache = require('memory-cache');

app.get('/api/books', (req, res) => {
  const cachedBooks = cache.get('books');
  if (cachedBooks) {
    return res.json(cachedBooks);
  }
  
  const books = readData(booksDataPath);
  cache.put('books', books, 60000); // Cache for 60 seconds
  res.json(books);
});
```

### Compression

```javascript
const compression = require('compression');
app.use(compression());
```

### Minification

Install:
```bash
npm install uglify-js clean-css
```

---

## Monitoring & Logging

### Error Logging

```javascript
const fs = require('fs');

function logError(error) {
  const log = `${new Date().toISOString()} - ${error}\n`;
  fs.appendFileSync('error.log', log);
}

process.on('uncaughtException', (error) => {
  logError(error);
  console.error(error);
});
```

### Performance Monitoring

```javascript
app.use((req, res, next) => {
  const start = Date.now();
  
  res.on('finish', () => {
    const duration = Date.now() - start;
    console.log(`${req.method} ${req.path} - ${res.statusCode} - ${duration}ms`);
  });
  
  next();
});
```

---

## Backup & Recovery

### Backup Strategy

1. **Daily Backups**
   ```bash
   # Create backup script (backup.js)
   const fs = require('fs');
   const path = require('path');
   
   const timestamp = new Date().toISOString().split('T')[0];
   const backupDir = `backup-${timestamp}`;
   
   fs.mkdirSync(backupDir);
   fs.copyFileSync('data/users.json', `${backupDir}/users.json`);
   fs.copyFileSync('data/books.json', `${backupDir}/books.json`);
   ```

2. **Cloud Storage**
   - Upload backups to AWS S3
   - Use cloud storage services

3. **Retention Policy**
   - Keep 7 daily backups
   - Keep 4 weekly backups
   - Keep 12 monthly backups

### Recovery

```bash
# Restore from backup
cp backup-2026-03-28/users.json data/users.json
cp backup-2026-03-28/books.json data/books.json
```

---

## Testing

### Unit Testing

Install Jest:
```bash
npm install --save-dev jest
```

Create test file:
```bash
# tests/api.test.js
const request = require('supertest');
const app = require('../server/server');

describe('POST /api/register', () => {
  test('Should register a new user', async () => {
    const res = await request(app)
      .post('/api/register')
      .send({
        name: 'Test User',
        email: 'test@example.com',
        phone: '1234567890'
      });
    
    expect(res.statusCode).toBe(201);
    expect(res.body.message).toBe('User registered successfully');
  });
});
```

Run tests:
```bash
npm test
```

---

## Troubleshooting

### Common Issues

**Issue: Port 3000 already in use**

Solution (Windows):
```bash
netstat -ano | findstr :3000
taskkill /PID <PID> /F
```

Solution (Mac/Linux):
```bash
lsof -i :3000
kill -9 <PID>
```

**Issue: Cannot connect to server**

Check:
1. Server is running
2. Port 3000 is open
3. Firewall allows port 3000
4. Network connectivity

**Issue: CORS errors**

Update server.js:
```javascript
const cors = require('cors');
app.use(cors({
  origin: 'http://localhost:3000',
  credentials: true
}));
```

**Issue: Data not persisting**

Check:
1. data/ folder exists
2. data/users.json and data/books.json files exist
3. Write permissions on data/ folder

---

## Security Checklist

- [ ] HTTPS enabled (production)
- [ ] Input validation on server
- [ ] SQL injection prevention (if using DB)
- [ ] XSS protection (HTML escaping)
- [ ] CSRF protection (if applicable)
- [ ] Rate limiting enabled
- [ ] Environment variables for sensitive data
- [ ] Regular security updates for dependencies
- [ ] Error messages don't reveal sensitive info
- [ ] Database credentials not in code

---

## Performance Benchmarks

### Expected Performance (Development)

- Page Load: < 2 seconds
- API Response Time: < 100ms
- Database Query: < 50ms

### Optimization Tips

1. Use caching for frequently accessed data
2. Implement pagination for large datasets
3. Use CDN for static assets
4. Enable gzip compression
5. Minimize database queries

---

## Scaling Considerations

### Horizontal Scaling

1. **Load Balancer**
   - Distribute traffic between multiple servers
   - Use nginx or HAProxy

2. **Session Management**
   - Share session store across servers
   - Use Redis for session storage

3. **Database**
   - Replicate database across regions
   - Implement read replicas

### Vertical Scaling

1. Increase server resources (CPU, RAM)
2. Optimize database indexes
3. Move to faster hardware

---

## Documentation References

- [Node.js Documentation](https://nodejs.org/docs/)
- [Express.js Guide](https://expressjs.com/)
- [MongoDB Manual](https://docs.mongodb.com/manual/)
- [Heroku Dev Center](https://devcenter.heroku.com/)

---

## Support

For deployment help or questions:
- Email: info@bookdonate.com
- GitHub: Create an issue in repository

---

Last Updated: March 28, 2026
