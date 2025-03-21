# Slurm Ubuntu Instalation
```
sudo apt update -y
sudo apt install slurmd slurmctld -y
sudo mkdir /etc/slurm-llnl/
sudo chmod 777 /etc/slurm-llnl
sudo mkdir /var/lib/slurm-llnl/
sudo mkdir /var/log/slurm-llnl/
sudo chmod 777 /var/lib/slurm-llnl/
sudo chmod 777 /var/log/slurm-llnl/
```

# Example File
```
wget https://github.com/nnardoto/PhD-UFES/blob/main/Tools/Slurm/slurm.conf
mv slurm.conf /etc/slurm-llnl/slurm.conf
```

# Last Line
```
slurmd -C >> /etc/slurm-llnl/slurm.conf
sudo ln -s /etc/slurm-llnl/slurm.conf /etc/slurm/slurm.conf
sudo service slurmctld restart && sudo service slurmd restart
```