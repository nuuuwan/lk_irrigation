# lk_irrigation 🇱🇰

![Status: Live](https://img.shields.io/badge/status-live-brightgreen)
![LastUpdated](https://img.shields.io/badge/last_updated-2026--12--15_05:33:27-green)

Realtime Data about *River Water Levels* in Sri Lanka, from the [Irrigation Deptartment](https://www.irrigation.gov.lk)'s [Hydrology and Disaster Management](https://www.irrigation.gov.lk/web/index.php?option=com_content&view=article&id=27&Itemid=128&lang=en) Division.

- [Complete Dataset](data/rwlds) with **342,905 measurements** from **39** stations.
- [Scrape and load logic](src/lk_irrigation/rwld/RiverWaterLevelDataLoadMixin.py)
- [Original Data source](https://www.arcgis.com/apps/dashboards/2cffe83c9ff5497d97375498bdf3ff38)

🇱🇰 River water alerts: 🟡 Panadugama — Alert; 🟡 Manampitiya — Alert; 🟡 Urawa — Alert
Source: Sri Lanka Irrigation Department https://www.irrigation.gov.lk
Repo: https://github.com/nuuuwan/lk_irrigation
## River Water Level Map

![River Water Level Map](images/map.png)

## Latest measurements

*There were **27** measurements in the last **1 hour**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-15 05:33:27 | Baddegama (Gin Ganga) | 2.28 | 🟢 Normal | 0.000 |  |
| 2026-12-15 05:33:07 | Baddegama (Gin Ganga) | 2.28 | 🟢 Normal | 0.000 |  |
| 2026-12-15 05:27:30 | Magura (Kalu Ganga) | 1.83 | 🟢 Normal | -0.013 |  |
| 2026-12-15 05:21:58 | Holombuwa (Kelani Ganga) | 1.37 | 🟢 Normal | -0.107 |  |
| 2026-12-15 05:21:20 | Pitabeddara (Nilwala Ganga) | 3.80 | 🟢 Normal | 2.769 | 🔺 Rising |
| 2026-12-15 05:20:54 | Pitabeddara (Nilwala Ganga) | 3.78 | 🟢 Normal | 2.769 | 🔺 Rising |
| 2026-12-15 05:14:00 | Thaldena (Mahaweli Ganga) | 0.98 | 🟢 Normal | -0.009 |  |
| 2026-12-15 05:13:28 | Panadugama (Nilwala Ganga) | 5.07 | 🟡 Alert | 5.058 | 🔺 Rising |
| 2026-12-15 05:12:53 | Ellagawa (Kalu Ganga) | 6.17 | 🟢 Normal | 0.188 | 🔺 Rising |
| 2026-12-15 05:11:45 | Thanamalwila (Kirindi Oya) | 2.23 | 🟢 Normal | -0.088 |  |
| 2026-12-15 05:11:27 | Panadugama (Nilwala Ganga) | 4.90 | 🟢 Normal | 5.058 | 🔺 Rising |
| 2026-12-15 05:08:28 | Katharagama (Menik Ganga) | 0.15 | 🟢 Normal | -0.028 |  |
| 2026-12-15 05:07:15 | Nagalagam Street (Kelani Ganga) | 0.76 | 🟢 Normal | 0.059 | 🔺 Rising |
| 2026-12-15 05:06:22 | Thawalama (Gin Ganga) | 1.72 | 🟢 Normal | 0.000 |  |
| 2026-12-15 05:05:55 | Urawa (Nilwala Ganga) | 2.92 | 🟡 Alert | -0.098 |  |
| 2026-12-15 05:05:39 | Norwood (Kelani Ganga) | 0.90 | 🟢 Normal | 0.039 | 🔺 Rising |
| 2026-12-15 05:05:37 | Rathnapura (Kalu Ganga) | 4.20 | 🟢 Normal | 0.109 | 🔺 Rising |
| 2026-12-15 05:05:20 | Glencourse (Kelani Ganga) | 12.83 | 🟢 Normal | 0.057 | 🔺 Rising |
| 2026-12-15 05:05:06 | Siyambalanduwa (Heda Oya) | 1.13 | 🟢 Normal | -0.010 |  |
| 2026-12-15 05:04:56 | Padiyathalawa (Maduru Oya) | 1.18 | 🟢 Normal | 0.000 |  |
| 2026-12-15 05:04:20 | Badalgama (Maha Oya) | 3.45 | 🟢 Normal | 0.222 | 🔺 Rising |
| 2026-12-15 05:03:48 | Kithulgala (Kelani Ganga) | 1.78 | 🟢 Normal | -0.068 |  |
| 2026-12-15 05:03:27 | Dunamale (Aththanagalu Oya) | 2.12 | 🟢 Normal | 0.000 |  |
| 2026-12-15 05:03:00 | Giriulla (Maha Oya) | 4.21 | 🟢 Normal | 0.217 | 🔺 Rising |
| 2026-12-15 05:02:40 | Nawalapitiya (Mahaweli Ganga) | 1.37 | 🟢 Normal | 0.020 | 🔺 Rising |
| 2026-12-15 05:02:32 | Hanwella (Kelani Ganga) | 3.41 | 🟢 Normal | 0.395 | 🔺 Rising |
| 2026-12-15 05:02:25 | Manampitiya (Mahaweli Ganga) | 3.13 | 🟡 Alert | -0.010 |  |

## Latest by Station

*⌛ = Latest measurement is older than **24 hours**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-15 05:13:28 | Panadugama (Nilwala Ganga) | 5.07 | 🟡 Alert | 5.058 | 🔺 Rising |
| 2026-12-15 05:02:25 | Manampitiya (Mahaweli Ganga) | 3.13 | 🟡 Alert | -0.010 |  |
| 2026-12-15 05:05:55 | Urawa (Nilwala Ganga) | 2.92 | 🟡 Alert | -0.098 |  |
| 2026-12-15 05:21:20 | Pitabeddara (Nilwala Ganga) | 3.80 | 🟢 Normal | 2.769 | 🔺 Rising |
| 2026-12-15 05:02:32 | Hanwella (Kelani Ganga) | 3.41 | 🟢 Normal | 0.395 | 🔺 Rising |
| 2026-12-15 05:04:20 | Badalgama (Maha Oya) | 3.45 | 🟢 Normal | 0.222 | 🔺 Rising |
| 2026-12-15 05:03:00 | Giriulla (Maha Oya) | 4.21 | 🟢 Normal | 0.217 | 🔺 Rising |
| 2026-12-15 05:12:53 | Ellagawa (Kalu Ganga) | 6.17 | 🟢 Normal | 0.188 | 🔺 Rising |
| 2026-12-15 05:05:37 | Rathnapura (Kalu Ganga) | 4.20 | 🟢 Normal | 0.109 | 🔺 Rising |
| 2026-12-15 05:01:37 | Kalawellawa (Millakanda) (Kalu Ganga) | 3.16 | 🟢 Normal | 0.081 | 🔺 Rising |
| 2026-12-14 18:02:01 | Weraganthota (Mahaweli Ganga) | -0.72 | 🟢 Normal | 0.081 | 🔺 Rising |
| 2026-12-15 05:07:15 | Nagalagam Street (Kelani Ganga) | 0.76 | 🟢 Normal | 0.059 | 🔺 Rising |
| 2026-12-15 05:05:20 | Glencourse (Kelani Ganga) | 12.83 | 🟢 Normal | 0.057 | 🔺 Rising |
| 2026-12-15 05:05:39 | Norwood (Kelani Ganga) | 0.90 | 🟢 Normal | 0.039 | 🔺 Rising |
| 2026-12-15 04:56:19 | Putupaula (Kalu Ganga) | 0.76 | 🟢 Normal | 0.027 | 🔺 Rising |
| 2026-12-15 05:02:40 | Nawalapitiya (Mahaweli Ganga) | 1.37 | 🟢 Normal | 0.020 | 🔺 Rising |
| 2026-12-15 03:00:44 | Thalgahagoda (Nilwala Ganga) | 0.58 | 🟢 Normal | 0.012 | 🔺 Rising |
| 2026-12-15 05:01:44 | Moragaswewa (Deduru Oya) | 3.88 | 🟢 Normal | 0.000 |  |
| 2026-12-15 04:02:20 | Yaka Wewa (Ma Oya) | 0.57 | 🟢 Normal | 0.000 |  |
| 2026-12-15 05:01:29 | Horowpothana (Yan Oya) | 2.50 | 🟢 Normal | 0.000 |  |
| 2026-12-14 18:04:34 | Galgamuwa (Mee Oya) | 1.10 | 🟢 Normal | 0.000 |  |
| 2026-12-15 05:33:27 | Baddegama (Gin Ganga) | 2.28 | 🟢 Normal | 0.000 |  |
| 2026-12-15 05:04:56 | Padiyathalawa (Maduru Oya) | 1.18 | 🟢 Normal | 0.000 |  |
| 2026-12-15 03:00:08 | Moraketiya (Walawe Ganga) | 1.90 | 🟢 Normal | 0.000 |  |
| 2026-12-15 05:03:27 | Dunamale (Aththanagalu Oya) | 2.12 | 🟢 Normal | 0.000 |  |
| 2026-12-14 18:01:49 | Thanthirimale (Malwathu Oya) | 2.50 | 🟢 Normal | 0.000 |  |
| 2026-12-15 05:06:22 | Thawalama (Gin Ganga) | 1.72 | 🟢 Normal | 0.000 |  |
| 2026-12-15 05:00:18 | Peradeniya (Mahaweli Ganga) | 3.52 | 🟢 Normal | 0.000 |  |
| 2026-12-15 05:14:00 | Thaldena (Mahaweli Ganga) | 0.98 | 🟢 Normal | -0.009 |  |
| 2026-12-15 05:05:06 | Siyambalanduwa (Heda Oya) | 1.13 | 🟢 Normal | -0.010 |  |
| 2026-12-15 05:27:30 | Magura (Kalu Ganga) | 1.83 | 🟢 Normal | -0.013 |  |
| 2026-12-15 05:08:28 | Katharagama (Menik Ganga) | 0.15 | 🟢 Normal | -0.028 |  |
| 2026-12-15 05:00:26 | Wellawaya (Kirindi Oya) | 1.40 | 🟢 Normal | -0.052 |  |
| 2026-12-15 05:03:48 | Kithulgala (Kelani Ganga) | 1.78 | 🟢 Normal | -0.068 |  |
| 2026-12-15 05:00:33 | Nakkala (Kumbukkan Oya) | 1.60 | 🟢 Normal | -0.071 |  |
| 2026-12-15 05:11:45 | Thanamalwila (Kirindi Oya) | 2.23 | 🟢 Normal | -0.088 |  |
| 2026-12-15 05:21:58 | Holombuwa (Kelani Ganga) | 1.37 | 🟢 Normal | -0.107 |  |
| 2026-12-15 04:02:16 | Kuda Oya (Kirindi Oya) | 2.05 | 🟢 Normal | -0.162 |  |
| 2026-12-15 05:02:23 | Deraniyagala (Kelani Ganga) | 1.71 | 🟢 Normal | -0.621 |  |

## River Water Level Charts by Station

### Panadugama (Nilwala Ganga)

![Panadugama](images/stations/panadugama.png)

### Manampitiya (Mahaweli Ganga)

![Manampitiya](images/stations/manampitiya.png)

### Urawa (Nilwala Ganga)

![Urawa](images/stations/urawa.png)

### Pitabeddara (Nilwala Ganga)

![Pitabeddara](images/stations/pitabeddara.png)

### Hanwella (Kelani Ganga)

![Hanwella](images/stations/hanwella.png)

### Badalgama (Maha Oya)

![Badalgama](images/stations/badalgama.png)

### Giriulla (Maha Oya)

![Giriulla](images/stations/giriulla.png)

### Ellagawa (Kalu Ganga)

![Ellagawa](images/stations/ellagawa.png)

### Rathnapura (Kalu Ganga)

![Rathnapura](images/stations/rathnapura.png)

### Kalawellawa (Millakanda) (Kalu Ganga)

![Kalawellawa (Millakanda)](images/stations/kalawellawa-(millakanda).png)

### Weraganthota (Mahaweli Ganga)

![Weraganthota](images/stations/weraganthota.png)

### Nagalagam Street (Kelani Ganga)

![Nagalagam Street](images/stations/nagalagam-street.png)

### Glencourse (Kelani Ganga)

![Glencourse](images/stations/glencourse.png)

### Norwood (Kelani Ganga)

![Norwood](images/stations/norwood.png)

### Putupaula (Kalu Ganga)

![Putupaula](images/stations/putupaula.png)

### Nawalapitiya (Mahaweli Ganga)

![Nawalapitiya](images/stations/nawalapitiya.png)

### Thalgahagoda (Nilwala Ganga)

![Thalgahagoda](images/stations/thalgahagoda.png)

### Moragaswewa (Deduru Oya)

![Moragaswewa](images/stations/moragaswewa.png)

### Yaka Wewa (Ma Oya)

![Yaka Wewa](images/stations/yaka-wewa.png)

### Horowpothana (Yan Oya)

![Horowpothana](images/stations/horowpothana.png)

### Galgamuwa (Mee Oya)

![Galgamuwa](images/stations/galgamuwa.png)

### Baddegama (Gin Ganga)

![Baddegama](images/stations/baddegama.png)

### Padiyathalawa (Maduru Oya)

![Padiyathalawa](images/stations/padiyathalawa.png)

### Moraketiya (Walawe Ganga)

![Moraketiya](images/stations/moraketiya.png)

### Dunamale (Aththanagalu Oya)

![Dunamale](images/stations/dunamale.png)

### Thanthirimale (Malwathu Oya)

![Thanthirimale](images/stations/thanthirimale.png)

### Thawalama (Gin Ganga)

![Thawalama](images/stations/thawalama.png)

### Peradeniya (Mahaweli Ganga)

![Peradeniya](images/stations/peradeniya.png)

### Thaldena (Mahaweli Ganga)

![Thaldena](images/stations/thaldena.png)

### Siyambalanduwa (Heda Oya)

![Siyambalanduwa](images/stations/siyambalanduwa.png)

### Magura (Kalu Ganga)

![Magura](images/stations/magura.png)

### Katharagama (Menik Ganga)

![Katharagama](images/stations/katharagama.png)

### Wellawaya (Kirindi Oya)

![Wellawaya](images/stations/wellawaya.png)

### Kithulgala (Kelani Ganga)

![Kithulgala](images/stations/kithulgala.png)

### Nakkala (Kumbukkan Oya)

![Nakkala](images/stations/nakkala.png)

### Thanamalwila (Kirindi Oya)

![Thanamalwila](images/stations/thanamalwila.png)

### Holombuwa (Kelani Ganga)

![Holombuwa](images/stations/holombuwa.png)

### Kuda Oya (Kirindi Oya)

![Kuda Oya](images/stations/kuda-oya.png)

### Deraniyagala (Kelani Ganga)

![Deraniyagala](images/stations/deraniyagala.png)

![Maintainer](https://img.shields.io/badge/maintainer-nuuuwan-red)
![MadeWith](https://img.shields.io/badge/made_with-python-blue)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)