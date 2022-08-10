Caution!
Every unit has it's own unique token. It can't be regenerated. You won't be able to return to stock firmware and use MiHome if you wouldn't make a backup of it. After gaining root access create a full rootfs backup with the following command:
[tar -cvpzf /tmp/lumi_stock.tar.gz -C / --exclude='./tmp/*' --exclude='./dev/*' --exclude='./run/*' --exclude='./proc/*' --exclude='./sys/*' .](tar -cvpzf /tmp/lumi_stock.tar.gz -C / --exclude='./tmp/*' --exclude='./dev/*' --exclude='./run/*' --exclude='./proc/*' --exclude='./sys/*' .)
