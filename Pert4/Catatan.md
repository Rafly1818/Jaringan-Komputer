# Catatan

## Untuk UP Network
```bash
containerlab deploy -t namafile.yml
```

## Untuk Down Network
```bash
containerlab destroy -t namafile.yml
```

## Untuk Mapping Network
```bash
containerlab graph -t namafile.yml --srv "127.0.0.1:80"
```
## Untuk Masuk Ke Router
```bash
docker exec -it clab-namafile-namarouter vtysh
```

## Untuk Masuk Ke PC
```bash
docker exec -it clab-namafile-namapc sh
```