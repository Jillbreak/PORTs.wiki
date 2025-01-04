 ports:
      - "4444-4554:4444"  # Диапазон портов для 110 сессий
    environment:
      - SE_NODE_MAX_SESSIONS=10  # Макс. сессий на ноду
      - SE_NODE_OVERRIDE_MAX_SESSIONS=true
      - SE_SESSION_REQUEST_TIMEOUT=14400  # 4 часа таймаут сессии
      - SE_SESSION_RETRY_INTERVAL=60
    volumes:
      - ./profiles:/opt/selenium/profiles
      - /dev/shm:/dev/shm
    deploy:
      resources:
        limits:
          cpus: 32'
          memory: 48G
    restart: always
