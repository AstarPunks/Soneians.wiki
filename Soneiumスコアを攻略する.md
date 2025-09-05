# 2025-09-05(金) 19:00

 * あと19日で攻略する必要がある

## Wallet 1

<img width="765" height="849" alt="image" src="https://github.com/user-attachments/assets/1b295b0f-3d0c-4cb7-904a-e19db73544e1" />

## Wallet 2

<img width="759" height="848" alt="image" src="https://github.com/user-attachments/assets/538e94d6-cc72-4bbb-a632-f56b5f8a8e5d" />

# 2025-09-06(土) 01:56

## WALLET 1

<img width="764" height="843" alt="image" src="https://github.com/user-attachments/assets/9280b0ff-3f35-4899-a90d-93ddb4ef8611" />

<img width="439" height="327" alt="image" src="https://github.com/user-attachments/assets/2efc29c6-fd9a-41f2-b0bd-355d75395a6e" />

```
for i in {1..100}; do
    delay=$(( RANDOM % 300 ))   # 0〜299秒のランダム遅延
    echo "Run $i: waiting $delay sec..."
    sleep "$delay"
    python3 UnregMetaMint.py
    sleep $((300 - delay))
done
```

