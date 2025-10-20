# 1. Скачать и добавить GPG-ключ в keyring (создадим папку, если её нет)
sudo install -d -m 0755 /etc/apt/keyrings
curl -fsSL https://keys.anydesk.com/repos/DEB-GPG-KEY | sudo gpg --dearmor -o /etc/apt/keyrings/anydesk.gpg

# 2. Добавить репозиторий с явным указанием signed-by
echo "deb [signed-by=/etc/apt/keyrings/anydesk.gpg] https://deb.anydesk.com/ all main" | sudo tee /etc/apt/sources.list.d/anydesk.list

# 3. Обновить кэш
sudo apt update

# 4. Начать установку
sudo apt install anydesk