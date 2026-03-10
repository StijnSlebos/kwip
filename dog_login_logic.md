# 🐕 Dog Login Logic — Developer README

## 🎯 Doel
Een extreem simpele, privacy‑vriendelijke login flow zonder gebruikersaccounts.
Gebruiker logt in met:

- **dog_name**
- **secret** (pincode of korte code)

Daaruit genereren we een **unieke hash (dog_id_hash)** die als identiteit dient.

Geen persoonsgegevens, geen email, geen Supabase Auth.

---

# 📁 Tabellenstructuur

## **dog_profiles**
```sql
create table dog_profiles (
  dog_uid uuid primary key default gen_random_uuid(),
  dog_name text not null,
  secret text not null,
  dog_id_hash text unique not null,
  created_at timestamptz default now()
);
```

## **walks**
```sql
create table walks (
  id uuid primary key default gen_random_uuid(),
  dog_id_hash text not null,
  started_at timestamptz default now(),
  ended_at timestamptz,
  path geography(linestring, 4326)
);
```

## **poops**
```sql
create table poops (
  id uuid primary key default gen_random_uuid(),
  dog_id_hash text not null,
  ts timestamptz default now(),
  geom geography(point, 4326)
);
```

---

# 🔐 Row Level Security (RLS)

Voor walks:
```sql
create policy "insert own walks"
on walks
for insert
to anon, authenticated
with check (dog_id_hash = current_setting('request.dog_id', true));

create policy "select own walks"
on walks
for select
to anon, authenticated
using (dog_id_hash = current_setting('request.dog_id', true));
```

Voor poops:
```sql
create policy "insert own poop"
on poops
for insert
to anon, authenticated
with check (dog_id_hash = current_setting('request.dog_id', true));

create policy "select own poop"
on poops
for select
to anon, authenticated
using (dog_id_hash = current_setting('request.dog_id', true));
```

---

# 🛠 Session context setter
```sql
create or replace function set_dog_id(dog_id text)
returns void
language sql
as $$
  select set_config('request.dog_id', dog_id, true);
$$;
```

---

# 🧮 Hash generatie (frontend)
```ts
async function makeDogIdHash(dogName: string, secret: string) {
  const input = `${dogName.toLowerCase()}__${secret}`;
  const bytes = new TextEncoder().encode(input);
  const digest = await crypto.subtle.digest("SHA-256", bytes);
  return "dog_" + Array.from(new Uint8Array(digest))
    .slice(0, 8)
    .map(b => b.toString(16).padStart(2, "0"))
    .join("");
}
```

---

# 🔐 Login flow

1. User voert in: `dog_name`, `secret`
2. Frontend berekent hash:
```ts
const dogIdHash = await makeDogIdHash(dogName, secret);
```
3. Validatie in Supabase:
```ts
const { data } = await supabase
  .from("dog_profiles")
  .select("*")
  .eq("dog_id_hash", dogIdHash)
  .single();
```
4. Opslaan:
```ts
localStorage.setItem("dogId", dogIdHash);
```
5. Set session context:
```ts
await supabase.rpc("set_dog_id", { dog_id: dogIdHash });
```
```ts
await supabase.from("poops").insert({
  dog_id_hash: dogIdHash,
  geom: `POINT(${lng} ${lat})`
});
```

---

# 📌 Resultaat
- Uniek per hond
- Geen persoonsgegevens
- Eenvoudige login
- Veilig & GDPR-vriendelijk
---
