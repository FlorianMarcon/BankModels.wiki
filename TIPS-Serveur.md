### TIPS Serveur

## Envoie de mail serveur

Voici les potentielles solutions:
* Il faut ouvrir le port smtp vers la sortie.
* Il faut autoriser l'accès au compte mail avec une faible authentification


## BUG REDIS MISCONF

```
(error) MISCONF Redis is configured to save RDB snapshots, but it is currently not able to persist on disk. Commands that may modify the data set are disabled, because this instance is configured to report errors during writes if RDB snapshotting fails (stop-writes-on-bgsave-error option). Please check the Redis logs for details about the RDB error.

```

Solution temporaire
```shell
redis-cli -h <hostname>
config set stop-writes-on-bgsave-error no
```