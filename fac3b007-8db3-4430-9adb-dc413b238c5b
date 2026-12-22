-- ICAR Study Monitoring App: Supabase SQL setup
-- Run this entire file in Supabase Dashboard > SQL Editor.
create extension if not exists pgcrypto;

create table if not exists public.profiles (
  id uuid primary key references auth.users(id) on delete cascade,
  username text not null unique,
  display_name text not null,
  role text not null default 'student' check (role in ('student','admin')),
  created_at timestamptz not null default now()
);

create table if not exists public.topic_progress (
  id uuid primary key default gen_random_uuid(),
  user_id uuid not null references public.profiles(id) on delete cascade,
  topic_key text not null,
  completed boolean not null default true,
  updated_at timestamptz not null default now(),
  unique(user_id, topic_key)
);
create index if not exists topic_progress_user_id_idx on public.topic_progress(user_id);

create or replace function public.handle_new_icar_user()
returns trigger language plpgsql security definer set search_path = public
as $$
begin
  insert into public.profiles(id, username, display_name, role)
  values (
    new.id,
    lower(coalesce(new.raw_user_meta_data->>'username','')),
    coalesce(new.raw_user_meta_data->>'display_name','Student'),
    'student'
  );
  return new;
end;
$$;

drop trigger if exists on_icar_auth_user_created on auth.users;
create trigger on_icar_auth_user_created after insert on auth.users
for each row execute procedure public.handle_new_icar_user();

create or replace function public.icar_is_admin()
returns boolean language sql stable security definer set search_path = public
as $$ select exists(select 1 from public.profiles where id = auth.uid() and role = 'admin'); $$;

alter table public.profiles enable row level security;
alter table public.topic_progress enable row level security;

drop policy if exists "profile read self or admin" on public.profiles;
create policy "profile read self or admin" on public.profiles for select to authenticated
using (id = auth.uid() or public.icar_is_admin());

drop policy if exists "student updates own profile without role change" on public.profiles;
create policy "student updates own profile without role change" on public.profiles for update to authenticated
using (id = auth.uid() and role = 'student') with check (id = auth.uid() and role = 'student');

drop policy if exists "student reads own progress admin reads all" on public.topic_progress;
create policy "student reads own progress admin reads all" on public.topic_progress for select to authenticated
using (user_id = auth.uid() or public.icar_is_admin());

drop policy if exists "student inserts own progress" on public.topic_progress;
create policy "student inserts own progress" on public.topic_progress for insert to authenticated
with check (user_id = auth.uid());

drop policy if exists "student updates own progress" on public.topic_progress;
create policy "student updates own progress" on public.topic_progress for update to authenticated
using (user_id = auth.uid()) with check (user_id = auth.uid());

drop policy if exists "student deletes own progress" on public.topic_progress;
create policy "student deletes own progress" on public.topic_progress for delete to authenticated
using (user_id = auth.uid());

grant select on public.profiles to authenticated;
grant update (display_name) on public.profiles to authenticated;
grant select, insert, update, delete on public.topic_progress to authenticated;

-- IMPORTANT: after registering your own account in the app, run this separately,
-- replacing YOUR_ADMIN_LOGIN_ID with your chosen Login ID:
-- update public.profiles set role = 'admin' where username = 'YOUR_ADMIN_LOGIN_ID';
