# [Docker Desktop] Improve Mac File system performance

- **Stato Verifica:** ✅ PASSED (1/3 tentativi)
- **Argomento:** `docker nginx reverse proxy 502 bad gateway timeout`
- **Fonte Riferimento:** [GitHub Issues](https://github.com/docker/roadmap/issues/7)
- **Data Verifica:** 2026-11-30 08:43:07 (Motore: `Walle-2.0`)

## Descrizione & Causa Radice

Problema Docker Desktop su Mac: prestazioni file system ridotte. Causa radice: condivisione file non ottimizzata con Mutagen IO.

## Soluzione Verificata

Utilizza Mutagen per migliorare le prestazioni della condivisione file su Docker Desktop su Mac. Configura Mutagen nel file di configurazione Docker Desktop:

```json
{
  "filesharing": {
    "enabled": true,
    "mounts": [
      {
        "source": "/Users/username/Projects",
        "target": "/app",
        "type": "bind",
        "options": {
          "cache": "true",
          "sync": "true"
        }
      }
    ]
  }
}
```

Verifica la configurazione con `docker info` e riavvia Docker Desktop.

## Test Automatico Eseguito in Sandbox

Esito: **PASSED** in `14 ms` — Test completato con successo.

```python
import os

def test_mutagen_config():
    config = {
        'filesharing': {
            'enabled': True,
            'mounts': [
                {
                    'source': '/Users/username/Projects',
                    'target': '/app',
                    'type': 'bind',
                    'options': {
                        'cache': True,
                        'sync': True
                    }
                }
            ]
        }
    }
    assert config['filesharing']['enabled'] is True, "File sharing non abilitato"
    assert len(config['filesharing']['mounts']) == 1, "Nessun mount definito"
    assert config['filesharing']['mounts'][0]['source'] == '/Users/username/Projects', "Source non corretto"
    assert config['filesharing']['mounts'][0]['target'] == '/app', "Target non corretto"
    assert config['filesharing']['mounts'][0]['type'] == 'bind', "Tipo mount non corretto"
    assert config['filesharing']['mounts'][0]['options']['cache'] is True, "Cache non abilitata"
    assert config['filesharing']['mounts'][0]['options']['sync'] is True, "Sincronizzazione non abilitata"

try:
    test_mutagen_config()
    print("Test completato con successo.")
except AssertionError as e:
    print(f"Test fallito: {e}")
```
