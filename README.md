-- ================================================================
--  MANAZEEASY — COMPLETE FRESH SETUP (DROP + RECREATE)
--  Run in: Supabase → SQL Editor → New Query → Paste → Run
--  WARNING: This drops all existing tables and recreates them
-- ================================================================

-- ══ STEP 1: DROP EVERYTHING (clean slate) ══
DROP FUNCTION IF EXISTS login_studio_auto(text,text) CASCADE;
DROP FUNCTION IF EXISTS register_studio(text,text,text,text,text,text) CASCADE;

DROP TABLE IF EXISTS employees        CASCADE;
DROP TABLE IF EXISTS services         CASCADE;
DROP TABLE IF EXISTS service_groups   CASCADE;
DROP TABLE IF EXISTS quotations       CASCADE;
DROP TABLE IF EXISTS deliverables_master CASCADE;
DROP TABLE IF EXISTS assets           CASCADE;
DROP TABLE IF EXISTS finance          CASCADE;
DROP TABLE IF EXISTS bookings         CASCADE;
DROP TABLE IF EXISTS enquiries        CASCADE;
DROP TABLE IF EXISTS team             CASCADE;
DROP TABLE IF EXISTS users            CASCADE;
DROP TABLE IF EXISTS studios          CASCADE;

-- ══ STEP 2: CREATE ALL TABLES ══

CREATE TABLE studios (
  id            uuid DEFAULT gen_random_uuid() PRIMARY KEY,
  name          text NOT NULL,
  owner_name    text,
  city          text,
  phone         text,
  email         text,
  address       text,
  instagram     text,
  pan_no        text,
  gst_no        text,
  logo_url      text,
  plan          text DEFAULT 'trial',
  plan_expires  date,
  is_active     boolean DEFAULT true,
  feature_flags jsonb DEFAULT null,
  inv_counter   integer DEFAULT 1,
  quot_counter  integer DEFAULT 1,
  created_at    timestamptz DEFAULT now()
);

CREATE TABLE users (
  id         uuid DEFAULT gen_random_uuid() PRIMARY KEY,
  studio_id  uuid REFERENCES studios(id) ON DELETE CASCADE,
  username   text NOT NULL,
  password   text NOT NULL,
  name       text,
  role       text DEFAULT 'user',
  created_at timestamptz DEFAULT now()
);

CREATE TABLE enquiries (
  id                uuid DEFAULT gen_random_uuid() PRIMARY KEY,
  studio_id         uuid REFERENCES studios(id) ON DELETE CASCADE,
  name              text,
  mobile            text,
  email             text,
  type              text,
  date              date,
  end_date          date,
  location          text,
  timing            text,
  budget            numeric DEFAULT 0,
  source            text,
  status            text DEFAULT 'New',
  notes             text,
  pricing_mode      text DEFAULT 'package',
  cost_mode         text DEFAULT 'package',
  line_items        jsonb DEFAULT '[]',
  deliverables_text text,
  tax               numeric DEFAULT 0,
  discount          numeric DEFAULT 0,
  created_at        timestamptz DEFAULT now()
);

CREATE TABLE team (
  id         uuid DEFAULT gen_random_uuid() PRIMARY KEY,
  studio_id  uuid REFERENCES studios(id) ON DELETE CASCADE,
  name       text,
  role       text,
  mobile     text,
  email      text,
  rate       numeric DEFAULT 0,
  created_at timestamptz DEFAULT now()
);

CREATE TABLE bookings (
  id             uuid DEFAULT gen_random_uuid() PRIMARY KEY,
  studio_id      uuid REFERENCES studios(id) ON DELETE CASCADE,
  name           text,
  mobile         text,
  type           text,
  date           date,
  end_date       date,
  location       text,
  timing         text,
  amount         numeric DEFAULT 0,
  paid           numeric DEFAULT 0,
  pay_mode       text DEFAULT 'Cash',
  pay_date       date,
  hours          numeric DEFAULT 0,
  deliverables   text,
  line_items     jsonb DEFAULT '[]',
  notes          text,
  project_status text DEFAULT 'Not Started',
  album_status   text DEFAULT 'Pending',
  work_status    text DEFAULT 'Shooting Pending',
  data_size_gb   numeric DEFAULT 0,
  coordinator_id uuid REFERENCES team(id) ON DELETE SET NULL,
  team_lead      uuid REFERENCES team(id) ON DELETE SET NULL,
  team_members   uuid[] DEFAULT '{}',
  equipment_ids  text[] DEFAULT '{}',
  cost_mode      text DEFAULT 'package',
  package_name   text,
  tax            numeric DEFAULT 0,
  created_at     timestamptz DEFAULT now()
);

CREATE TABLE finance (
  id          uuid DEFAULT gen_random_uuid() PRIMARY KEY,
  studio_id   uuid REFERENCES studios(id) ON DELETE CASCADE,
  type        text,
  date        date,
  category    text,
  description text,
  amount      numeric DEFAULT 0,
  mode        text,
  booking_id  uuid REFERENCES bookings(id) ON DELETE SET NULL,
  created_at  timestamptz DEFAULT now()
);

CREATE TABLE assets (
  id             uuid DEFAULT gen_random_uuid() PRIMARY KEY,
  studio_id      uuid REFERENCES studios(id) ON DELETE CASCADE,
  name           text NOT NULL,
  category       text,
  brand          text,
  serial_no      text,
  purchase_date  date,
  purchase_value numeric DEFAULT 0,
  current_value  numeric DEFAULT 0,
  status         text DEFAULT 'Available',
  assigned_to    uuid REFERENCES team(id) ON DELETE SET NULL,
  notes          text,
  created_at     timestamptz DEFAULT now()
);

CREATE TABLE deliverables_master (
  id            uuid DEFAULT gen_random_uuid() PRIMARY KEY,
  studio_id     uuid REFERENCES studios(id) ON DELETE CASCADE,
  name          text NOT NULL,
  category      text DEFAULT 'Other',
  default_unit  text DEFAULT 'Nos',
  default_price numeric DEFAULT 0,
  description   text,
  created_at    timestamptz DEFAULT now()
);

CREATE TABLE quotations (
  id            uuid DEFAULT gen_random_uuid() PRIMARY KEY,
  studio_id     uuid REFERENCES studios(id) ON DELETE CASCADE,
  client_name   text NOT NULL,
  mobile        text,
  event_type    text,
  event_date    date,
  location      text,
  valid_until   date,
  pricing_mode  text DEFAULT 'package',
  package_price numeric DEFAULT 0,
  line_items    jsonb DEFAULT '[]',
  discount      numeric DEFAULT 0,
  total_amount  numeric DEFAULT 0,
  status        text DEFAULT 'Draft',
  notes         text,
  created_at    timestamptz DEFAULT now()
);

CREATE TABLE service_groups (
  id          uuid DEFAULT gen_random_uuid() PRIMARY KEY,
  studio_id   uuid REFERENCES studios(id) ON DELETE CASCADE,
  name        text NOT NULL,
  description text,
  created_at  timestamptz DEFAULT now()
);

CREATE TABLE services (
  id          uuid DEFAULT gen_random_uuid() PRIMARY KEY,
  studio_id   uuid REFERENCES studios(id) ON DELETE CASCADE,
  group_id    uuid REFERENCES service_groups(id) ON DELETE SET NULL,
  name        text NOT NULL,
  price       numeric DEFAULT 0,
  duration    text,
  includes    text,
  notes       text,
  created_at  timestamptz DEFAULT now()
);

CREATE TABLE employees (
  id                 uuid DEFAULT gen_random_uuid() PRIMARY KEY,
  studio_id          uuid REFERENCES studios(id) ON DELETE CASCADE,
  emp_id             text,
  name               text NOT NULL,
  designation        text,
  joining_date       date,
  contact            text,
  emergency_contact  text,
  address            text,
  blood_group        text,
  identity           text,
  monthly_ctc        numeric DEFAULT 0,
  daily_rate         numeric DEFAULT 0,
  pt_tds             numeric DEFAULT 0,
  advance            numeric DEFAULT 0,
  incentives         numeric DEFAULT 0,
  net_payable        numeric DEFAULT 0,
  total_days         integer DEFAULT 30,
  days_worked        integer DEFAULT 0,
  leaves             integer DEFAULT 0,
  overtime           numeric DEFAULT 0,
  performance_rating text,
  bank_name          text,
  account_no         text,
  ifsc               text,
  created_at         timestamptz DEFAULT now()
);

-- ══ STEP 3: ROW LEVEL SECURITY ══
ALTER TABLE studios          ENABLE ROW LEVEL SECURITY;
ALTER TABLE users            ENABLE ROW LEVEL SECURITY;
ALTER TABLE enquiries        ENABLE ROW LEVEL SECURITY;
ALTER TABLE bookings         ENABLE ROW LEVEL SECURITY;
ALTER TABLE finance          ENABLE ROW LEVEL SECURITY;
ALTER TABLE team             ENABLE ROW LEVEL SECURITY;
ALTER TABLE assets           ENABLE ROW LEVEL SECURITY;
ALTER TABLE deliverables_master ENABLE ROW LEVEL SECURITY;
ALTER TABLE quotations       ENABLE ROW LEVEL SECURITY;
ALTER TABLE service_groups   ENABLE ROW LEVEL SECURITY;
ALTER TABLE services         ENABLE ROW LEVEL SECURITY;
ALTER TABLE employees        ENABLE ROW LEVEL SECURITY;

CREATE POLICY "open" ON studios          FOR ALL USING (true) WITH CHECK (true);
CREATE POLICY "open" ON users            FOR ALL USING (true) WITH CHECK (true);
CREATE POLICY "open" ON enquiries        FOR ALL USING (true) WITH CHECK (true);
CREATE POLICY "open" ON bookings         FOR ALL USING (true) WITH CHECK (true);
CREATE POLICY "open" ON finance          FOR ALL USING (true) WITH CHECK (true);
CREATE POLICY "open" ON team             FOR ALL USING (true) WITH CHECK (true);
CREATE POLICY "open" ON assets           USING (true) WITH CHECK (true);
CREATE POLICY "open" ON deliverables_master FOR ALL USING (true) WITH CHECK (true);
CREATE POLICY "open" ON quotations       FOR ALL USING (true) WITH CHECK (true);
CREATE POLICY "open" ON service_groups   FOR ALL USING (true) WITH CHECK (true);
CREATE POLICY "open" ON services         FOR ALL USING (true) WITH CHECK (true);
CREATE POLICY "open" ON employees        FOR ALL USING (true) WITH CHECK (true);

-- ══ STEP 4: GRANTS ══
GRANT USAGE  ON SCHEMA public TO anon, authenticated, service_role;
GRANT ALL    ON ALL TABLES    IN SCHEMA public TO anon, authenticated, service_role;
GRANT ALL    ON ALL SEQUENCES IN SCHEMA public TO anon, authenticated, service_role;

-- ══ STEP 5: RPCs ══
CREATE OR REPLACE FUNCTION login_studio_auto(p_username text, p_password text)
RETURNS json LANGUAGE plpgsql SECURITY DEFINER AS $$
DECLARE v_user record; v_studio record;
BEGIN
  SELECT * INTO v_user FROM public.users
  WHERE username = p_username AND password = p_password LIMIT 1;
  IF NOT FOUND THEN
    RETURN json_build_object('success',false,'error','Invalid username or password');
  END IF;
  SELECT * INTO v_studio FROM public.studios
  WHERE id = v_user.studio_id AND is_active = true LIMIT 1;
  IF NOT FOUND THEN
    RETURN json_build_object('success',false,'error','Studio not found or suspended.');
  END IF;
  RETURN json_build_object('success',true,'user',row_to_json(v_user),'studio',row_to_json(v_studio));
END;
$$;
GRANT EXECUTE ON FUNCTION login_studio_auto TO anon, authenticated;

CREATE OR REPLACE FUNCTION register_studio(
  p_studio_name text, p_owner_name text, p_city text,
  p_phone text, p_username text, p_password text
)
RETURNS json LANGUAGE plpgsql SECURITY DEFINER AS $$
DECLARE v_studio_id uuid; v_user_id uuid; v_expires date;
BEGIN
  -- Check username not taken
  IF EXISTS (SELECT 1 FROM public.users WHERE username = p_username) THEN
    RETURN json_build_object('success',false,'error','Username already taken. Please choose another.');
  END IF;
  -- Check studio name not duplicate
  IF EXISTS (SELECT 1 FROM public.studios WHERE lower(name) = lower(p_studio_name)) THEN
    RETURN json_build_object('success',false,'error','A studio with this name already exists.');
  END IF;
  v_expires := CURRENT_DATE + INTERVAL '14 days';
  INSERT INTO public.studios (name,owner_name,city,phone,plan,plan_expires,is_active,inv_counter,quot_counter)
  VALUES (p_studio_name,p_owner_name,p_city,p_phone,'trial',v_expires,true,1,1)
  RETURNING id INTO v_studio_id;
  INSERT INTO public.users (studio_id,username,password,name,role)
  VALUES (v_studio_id,p_username,p_password,p_owner_name,'admin')
  RETURNING id INTO v_user_id;
  RETURN json_build_object('success',true,'studio_id',v_studio_id,'user_id',v_user_id,'expires',v_expires::text);
END;
$$;
GRANT EXECUTE ON FUNCTION register_studio TO anon, authenticated;

-- ══ STEP 6: SEED मैत्री PHOTOS ══
INSERT INTO studios (name, owner_name, city, plan, plan_expires, is_active)
VALUES ('मैत्री Photos', 'Prashant Wagh', 'Chh. Sambhajinagar', 'studio_plus', '2099-12-31', true);

INSERT INTO users (studio_id, username, password, name, role) VALUES
((SELECT id FROM studios WHERE name='मैत्री Photos'),
 'admin','admin123','Prashant Wagh','admin'),
((SELECT id FROM studios WHERE name='मैत्री Photos'),
 'staff1','staff123','Staff Member','user'),
((SELECT id FROM studios WHERE name='मैत्री Photos'),
 'reception','recep123','Receptionist','receptionist'),
((SELECT id FROM studios WHERE name='मैत्री Photos'),
 'superadmin','Maitree@SuperAdmin2025','Super Admin','superadmin');

-- ══ STEP 7: SEED DELIVERABLES ══
INSERT INTO deliverables_master (studio_id,name,category,default_unit,default_price,description)
SELECT s.id, d.nm, d.cat, d.unt, d.prc, d.dsc
FROM studios s
CROSS JOIN (VALUES
  ('Candid Album','Album','Nos',5000,'12x36 inches, 30 spreads'),
  ('Traditional Album','Album','Nos',3500,'Traditional bound photo album'),
  ('Highlight Reel','Reel / Highlight','Nos',2500,'3-5 minute cinematic highlight'),
  ('Wedding Film','Video','Nos',8000,'Full length wedding documentary'),
  ('Candid Photography','Photography','Hours',2000,'Candid moment photography'),
  ('Drone Coverage','Drone','Hours',3000,'Aerial drone videography'),
  ('Pre-Wedding Shoot','Photography','Set',7000,'Outdoor pre-wedding shoot'),
  ('Same Day Edit','Reel / Highlight','Nos',4000,'Same day highlight reel'),
  ('Photo Prints','Print','Nos',50,'Per 4x6 photo print'),
  ('Digital Delivery','Digital Delivery','GB',200,'Per GB of digital files')
) AS d(nm,cat,unt,prc,dsc)
WHERE s.name = 'मैत्री Photos';

-- ══ STEP 8: VERIFY ══
SELECT 'studios'             AS tbl, count(*) FROM studios            UNION ALL
SELECT 'users',                       count(*) FROM users              UNION ALL
SELECT 'enquiries',                   count(*) FROM enquiries          UNION ALL
SELECT 'bookings',                    count(*) FROM bookings           UNION ALL
SELECT 'finance',                     count(*) FROM finance            UNION ALL
SELECT 'team',                        count(*) FROM team               UNION ALL
SELECT 'assets',                      count(*) FROM assets             UNION ALL
SELECT 'deliverables_master',         count(*) FROM deliverables_master UNION ALL
SELECT 'quotations',                  count(*) FROM quotations         UNION ALL
SELECT 'service_groups',              count(*) FROM service_groups     UNION ALL
SELECT 'services',                    count(*) FROM services           UNION ALL
SELECT 'employees',                   count(*) FROM employees;

-- ✅ EXPECTED RESULT:
-- studios              1
-- users                4
-- deliverables_master  10
-- all others           0
