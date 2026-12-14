# lk_irrigation 🇱🇰

![Status: Live](https://img.shields.io/badge/status-live-brightgreen)
![LastUpdated](https://img.shields.io/badge/last_updated-2026--12--15_04:10:45-green)

Realtime Data about *River Water Levels* in Sri Lanka, from the [Irrigation Deptartment](https://www.irrigation.gov.lk)'s [Hydrology and Disaster Management](https://www.irrigation.gov.lk/web/index.php?option=com_content&view=article&id=27&Itemid=128&lang=en) Division.

- [Complete Dataset](data/rwlds) with **342,868 measurements** from **39** stations.
- [Scrape and load logic](src/lk_irrigation/rwld/RiverWaterLevelDataLoadMixin.py)
- [Original Data source](https://www.arcgis.com/apps/dashboards/2cffe83c9ff5497d97375498bdf3ff38)

🇱🇰 River water alerts: 🟡 Manampitiya — Alert; 🟡 Urawa — Alert
Source: Sri Lanka Irrigation Department https://www.irrigation.gov.lk
Repo: https://github.com/nuuuwan/lk_irrigation
## River Water Level Map

![River Water Level Map](images/map.png)

## Latest measurements

*There were **27** measurements in the last **1 hour**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-15 04:10:45 | Urawa (Nilwala Ganga) | 3.01 | 🟡 Alert | -0.597 |  |
| 2026-12-15 04:09:41 | Horowpothana (Yan Oya) | 2.50 | 🟢 Normal | 0.009 | 🔺 Rising |
| 2026-12-15 04:09:31 | Kalawellawa (Millakanda) (Kalu Ganga) | 3.09 | 🟢 Normal | 0.112 | 🔺 Rising |
| 2026-12-15 04:08:50 | Holombuwa (Kelani Ganga) | 1.50 | 🟢 Normal | -0.069 |  |
| 2026-12-15 04:07:50 | Hanwella (Kelani Ganga) | 3.05 | 🟢 Normal | 0.434 | 🔺 Rising |
| 2026-12-15 04:07:34 | Siyambalanduwa (Heda Oya) | 1.14 | 🟢 Normal | 0.019 | 🔺 Rising |
| 2026-12-15 04:05:03 | Thawalama (Gin Ganga) | 1.72 | 🟢 Normal | 0.000 |  |
| 2026-12-15 04:04:53 | Giriulla (Maha Oya) | 4.00 | 🟢 Normal | 0.506 | 🔺 Rising |
| 2026-12-15 04:04:48 | Rathnapura (Kalu Ganga) | 4.09 | 🟢 Normal | 0.141 | 🔺 Rising |
| 2026-12-15 04:04:45 | Nagalagam Street (Kelani Ganga) | 0.70 | 🟢 Normal | 0.100 | 🔺 Rising |
| 2026-12-15 04:04:26 | Padiyathalawa (Maduru Oya) | 1.18 | 🟢 Normal | 0.000 |  |
| 2026-12-15 04:04:19 | Manampitiya (Mahaweli Ganga) | 3.14 | 🟡 Alert | 0.000 |  |
| 2026-12-15 04:04:19 | Norwood (Kelani Ganga) | 0.86 | 🟢 Normal | -0.011 |  |
| 2026-12-15 04:04:16 | Katharagama (Menik Ganga) | 0.18 | 🟢 Normal | -0.020 |  |
| 2026-12-15 04:04:04 | Thaldena (Mahaweli Ganga) | 0.99 | 🟢 Normal | 0.019 | 🔺 Rising |
| 2026-12-15 04:03:10 | Wellawaya (Kirindi Oya) | 1.45 | 🟢 Normal | -0.346 |  |
| 2026-12-15 04:02:49 | Dunamale (Aththanagalu Oya) | 2.12 | 🟢 Normal | 0.024 | 🔺 Rising |
| 2026-12-15 04:02:34 | Ellagawa (Kalu Ganga) | 5.95 | 🟢 Normal | 0.419 | 🔺 Rising |
| 2026-12-15 04:02:31 | Peradeniya (Mahaweli Ganga) | 3.52 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-15 04:02:20 | Yaka Wewa (Ma Oya) | 0.57 | 🟢 Normal | 0.000 |  |
| 2026-12-15 04:02:18 | Kithulgala (Kelani Ganga) | 1.85 | 🟢 Normal | 0.000 |  |
| 2026-12-15 04:02:16 | Kuda Oya (Kirindi Oya) | 2.05 | 🟢 Normal | -0.162 |  |
| 2026-12-15 04:02:10 | Nawalapitiya (Mahaweli Ganga) | 1.35 | 🟢 Normal | 0.021 | 🔺 Rising |
| 2026-12-15 04:02:08 | Moragaswewa (Deduru Oya) | 3.88 | 🟢 Normal | 0.000 |  |
| 2026-12-15 04:02:07 | Badalgama (Maha Oya) | 3.22 | 🟢 Normal | 0.062 | 🔺 Rising |
| 2026-12-15 04:01:57 | Glencourse (Kelani Ganga) | 12.77 | 🟢 Normal | 0.223 | 🔺 Rising |
| 2026-12-15 04:01:17 | Nakkala (Kumbukkan Oya) | 1.67 | 🟢 Normal | -0.031 |  |

## Latest by Station

*⌛ = Latest measurement is older than **24 hours**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-15 04:04:19 | Manampitiya (Mahaweli Ganga) | 3.14 | 🟡 Alert | 0.000 |  |
| 2026-12-15 04:10:45 | Urawa (Nilwala Ganga) | 3.01 | 🟡 Alert | -0.597 |  |
| 2026-12-15 03:16:50 | Panadugama (Nilwala Ganga) | 4.61 | 🟢 Normal | 0.642 | 🔺 Rising |
| 2026-12-15 04:04:53 | Giriulla (Maha Oya) | 4.00 | 🟢 Normal | 0.506 | 🔺 Rising |
| 2026-12-15 04:07:50 | Hanwella (Kelani Ganga) | 3.05 | 🟢 Normal | 0.434 | 🔺 Rising |
| 2026-12-15 03:08:38 | Thanamalwila (Kirindi Oya) | 2.41 | 🟢 Normal | 0.431 | 🔺 Rising |
| 2026-12-15 04:02:34 | Ellagawa (Kalu Ganga) | 5.95 | 🟢 Normal | 0.419 | 🔺 Rising |
| 2026-12-15 04:01:57 | Glencourse (Kelani Ganga) | 12.77 | 🟢 Normal | 0.223 | 🔺 Rising |
| 2026-12-15 04:04:48 | Rathnapura (Kalu Ganga) | 4.09 | 🟢 Normal | 0.141 | 🔺 Rising |
| 2026-12-15 04:09:31 | Kalawellawa (Millakanda) (Kalu Ganga) | 3.09 | 🟢 Normal | 0.112 | 🔺 Rising |
| 2026-12-15 04:04:45 | Nagalagam Street (Kelani Ganga) | 0.70 | 🟢 Normal | 0.100 | 🔺 Rising |
| 2026-12-14 18:02:01 | Weraganthota (Mahaweli Ganga) | -0.72 | 🟢 Normal | 0.081 | 🔺 Rising |
| 2026-12-15 03:19:08 | Pitabeddara (Nilwala Ganga) | 3.68 | 🟢 Normal | 0.062 | 🔺 Rising |
| 2026-12-15 04:02:07 | Badalgama (Maha Oya) | 3.22 | 🟢 Normal | 0.062 | 🔺 Rising |
| 2026-12-15 03:04:56 | Putupaula (Kalu Ganga) | 0.71 | 🟢 Normal | 0.050 | 🔺 Rising |
| 2026-12-15 04:02:49 | Dunamale (Aththanagalu Oya) | 2.12 | 🟢 Normal | 0.024 | 🔺 Rising |
| 2026-12-15 04:02:10 | Nawalapitiya (Mahaweli Ganga) | 1.35 | 🟢 Normal | 0.021 | 🔺 Rising |
| 2026-12-15 04:07:34 | Siyambalanduwa (Heda Oya) | 1.14 | 🟢 Normal | 0.019 | 🔺 Rising |
| 2026-12-15 04:04:04 | Thaldena (Mahaweli Ganga) | 0.99 | 🟢 Normal | 0.019 | 🔺 Rising |
| 2026-12-15 03:19:26 | Baddegama (Gin Ganga) | 2.28 | 🟢 Normal | 0.017 | 🔺 Rising |
| 2026-12-15 03:00:44 | Thalgahagoda (Nilwala Ganga) | 0.58 | 🟢 Normal | 0.012 | 🔺 Rising |
| 2026-12-15 04:02:31 | Peradeniya (Mahaweli Ganga) | 3.52 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-15 04:09:41 | Horowpothana (Yan Oya) | 2.50 | 🟢 Normal | 0.009 | 🔺 Rising |
| 2026-12-15 04:02:18 | Kithulgala (Kelani Ganga) | 1.85 | 🟢 Normal | 0.000 |  |
| 2026-12-15 04:02:08 | Moragaswewa (Deduru Oya) | 3.88 | 🟢 Normal | 0.000 |  |
| 2026-12-15 04:02:20 | Yaka Wewa (Ma Oya) | 0.57 | 🟢 Normal | 0.000 |  |
| 2026-12-14 18:04:34 | Galgamuwa (Mee Oya) | 1.10 | 🟢 Normal | 0.000 |  |
| 2026-12-15 04:04:26 | Padiyathalawa (Maduru Oya) | 1.18 | 🟢 Normal | 0.000 |  |
| 2026-12-15 03:00:08 | Moraketiya (Walawe Ganga) | 1.90 | 🟢 Normal | 0.000 |  |
| 2026-12-14 18:01:49 | Thanthirimale (Malwathu Oya) | 2.50 | 🟢 Normal | 0.000 |  |
| 2026-12-15 04:05:03 | Thawalama (Gin Ganga) | 1.72 | 🟢 Normal | 0.000 |  |
| 2026-12-15 04:04:19 | Norwood (Kelani Ganga) | 0.86 | 🟢 Normal | -0.011 |  |
| 2026-12-15 04:04:16 | Katharagama (Menik Ganga) | 0.18 | 🟢 Normal | -0.020 |  |
| 2026-12-15 04:01:17 | Nakkala (Kumbukkan Oya) | 1.67 | 🟢 Normal | -0.031 |  |
| 2026-12-15 04:08:50 | Holombuwa (Kelani Ganga) | 1.50 | 🟢 Normal | -0.069 |  |
| 2026-12-15 03:41:47 | Magura (Kalu Ganga) | 1.85 | 🟢 Normal | -0.071 |  |
| 2026-12-15 04:02:16 | Kuda Oya (Kirindi Oya) | 2.05 | 🟢 Normal | -0.162 |  |
| 2026-12-15 03:09:46 | Deraniyagala (Kelani Ganga) | 2.21 | 🟢 Normal | -0.205 |  |
| 2026-12-15 04:03:10 | Wellawaya (Kirindi Oya) | 1.45 | 🟢 Normal | -0.346 |  |

## River Water Level Charts by Station

### Manampitiya (Mahaweli Ganga)

![Manampitiya](images/stations/manampitiya.png)

### Urawa (Nilwala Ganga)

![Urawa](images/stations/urawa.png)

### Panadugama (Nilwala Ganga)

![Panadugama](images/stations/panadugama.png)

### Giriulla (Maha Oya)

![Giriulla](images/stations/giriulla.png)

### Hanwella (Kelani Ganga)

![Hanwella](images/stations/hanwella.png)

### Thanamalwila (Kirindi Oya)

![Thanamalwila](images/stations/thanamalwila.png)

### Ellagawa (Kalu Ganga)

![Ellagawa](images/stations/ellagawa.png)

### Glencourse (Kelani Ganga)

![Glencourse](images/stations/glencourse.png)

### Rathnapura (Kalu Ganga)

![Rathnapura](images/stations/rathnapura.png)

### Kalawellawa (Millakanda) (Kalu Ganga)

![Kalawellawa (Millakanda)](images/stations/kalawellawa-(millakanda).png)

### Nagalagam Street (Kelani Ganga)

![Nagalagam Street](images/stations/nagalagam-street.png)

### Weraganthota (Mahaweli Ganga)

![Weraganthota](images/stations/weraganthota.png)

### Pitabeddara (Nilwala Ganga)

![Pitabeddara](images/stations/pitabeddara.png)

### Badalgama (Maha Oya)

![Badalgama](images/stations/badalgama.png)

### Putupaula (Kalu Ganga)

![Putupaula](images/stations/putupaula.png)

### Dunamale (Aththanagalu Oya)

![Dunamale](images/stations/dunamale.png)

### Nawalapitiya (Mahaweli Ganga)

![Nawalapitiya](images/stations/nawalapitiya.png)

### Siyambalanduwa (Heda Oya)

![Siyambalanduwa](images/stations/siyambalanduwa.png)

### Thaldena (Mahaweli Ganga)

![Thaldena](images/stations/thaldena.png)

### Baddegama (Gin Ganga)

![Baddegama](images/stations/baddegama.png)

### Thalgahagoda (Nilwala Ganga)

![Thalgahagoda](images/stations/thalgahagoda.png)

### Peradeniya (Mahaweli Ganga)

![Peradeniya](images/stations/peradeniya.png)

### Horowpothana (Yan Oya)

![Horowpothana](images/stations/horowpothana.png)

### Kithulgala (Kelani Ganga)

![Kithulgala](images/stations/kithulgala.png)

### Moragaswewa (Deduru Oya)

![Moragaswewa](images/stations/moragaswewa.png)

### Yaka Wewa (Ma Oya)

![Yaka Wewa](images/stations/yaka-wewa.png)

### Galgamuwa (Mee Oya)

![Galgamuwa](images/stations/galgamuwa.png)

### Padiyathalawa (Maduru Oya)

![Padiyathalawa](images/stations/padiyathalawa.png)

### Moraketiya (Walawe Ganga)

![Moraketiya](images/stations/moraketiya.png)

### Thanthirimale (Malwathu Oya)

![Thanthirimale](images/stations/thanthirimale.png)

### Thawalama (Gin Ganga)

![Thawalama](images/stations/thawalama.png)

### Norwood (Kelani Ganga)

![Norwood](images/stations/norwood.png)

### Katharagama (Menik Ganga)

![Katharagama](images/stations/katharagama.png)

### Nakkala (Kumbukkan Oya)

![Nakkala](images/stations/nakkala.png)

### Holombuwa (Kelani Ganga)

![Holombuwa](images/stations/holombuwa.png)

### Magura (Kalu Ganga)

![Magura](images/stations/magura.png)

### Kuda Oya (Kirindi Oya)

![Kuda Oya](images/stations/kuda-oya.png)

### Deraniyagala (Kelani Ganga)

![Deraniyagala](images/stations/deraniyagala.png)

### Wellawaya (Kirindi Oya)

![Wellawaya](images/stations/wellawaya.png)

![Maintainer](https://img.shields.io/badge/maintainer-nuuuwan-red)
![MadeWith](https://img.shields.io/badge/made_with-python-blue)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)