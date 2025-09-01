## Issue: Laravel file errors (No such file or directory) occur because the paths used for chown and chmod are incorrect. The project is located at:

``` 
/home/trucklinkgy-admin/htdocs/admin.trucklinkgy.com

```

Fix:

Set correct ownership:

```

sudo chown -R www-data:www-data storage public/storage

```


Set correct permissions:
```

sudo chmod -R 755 storage public/storage
```


Create storage symlink (if missing):
```

php artisan storage:link

```


✅ This ensures Laravel can write files to storage and public/storage, preventing "No such file or directory" errors.
