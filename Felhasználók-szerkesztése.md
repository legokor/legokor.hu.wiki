A felhasználók a `_members` mappában laknak, minden tag külön fájlban.

A felhasználóknál az oldal törzse sehol nem látszik, a releváns front matter tagek a következők:

- `layout`: `user`
- `name`: a tag neve
- `username`: felhasználónév
- `roles`: a tag pozícióinak felsorolása (ami nem projektvezetés, azt a projektek oldalából következteti ki az oldal)
- `contact`: elérhetőségek, ennek két leszármazottja lehet az email és a phone
- `image`: a felhasználó profilképe

Példának érdemes Mormota fájlját megnézni, ott mindegyik fel van használva.