to change Shopcart Password You can go to the link https://dev.aronawa.com/account/password/change

<img width="1679" alt="Screen Shot 2022-04-14 at 8 52 30 AM" src="https://user-images.githubusercontent.com/97868998/163298616-ca6dd2ed-8a0e-42c1-91ba-10774b1d9361.png">

***

**Request URL:**
```https://dev.bhinnekalocal.com/shark-backend/account/contact/{userId}/password-change```

**Payload:**
```
{
   "old": "!Bhinneka123",
   "new": "Bhinneka321!"
}
```

| Label | Object | Type |
| --- | --- | --- |
| Password Sekarang | old | String |
| Password Baru | new | String |

**Method:**
```POST```

***

**Requirement for new Password**
```

1. Minimum 8 character
2. should be contains one number
3. should be contains one capital letter
4. should be contains one lowercase letter
5. should be contains one special character or symbol

```


