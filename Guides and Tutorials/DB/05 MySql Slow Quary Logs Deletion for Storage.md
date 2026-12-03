

## Step 1 – Rename the existing log
```bash
sudo mv /var/log/mysql/slow-query.log /var/log/mysql/slow-query.log.old
```

## Step 2 – Ask MySQL to reopen the slow query log

```bash
sudo mysql -e "FLUSH SLOW LOGS;"
```

## Step 3 – Verify the new log

```bash
sudo ls -lh /var/log/mysql/slow-query.log*
```

## Step 4 – Remove the old log

```bash
sudo rm -f /var/log/mysql/slow-query.log.old
```

