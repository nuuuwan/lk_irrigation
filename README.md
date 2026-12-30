# lk_irrigation 🇱🇰

![Status: Live](https://img.shields.io/badge/status-live-brightgreen)
![LastUpdated](https://img.shields.io/badge/last_updated-2026--12--30_07:25:37-green)

Realtime Data about *River Water Levels* in Sri Lanka, from the [Irrigation Deptartment](https://www.irrigation.gov.lk)'s [Hydrology and Disaster Management](https://www.irrigation.gov.lk/web/index.php?option=com_content&view=article&id=27&Itemid=128&lang=en) Division.

- [Complete Dataset](data/rwlds) with **356,420 measurements** from **39** stations.
- [Scrape and load logic](src/lk_irrigation/rwld/RiverWaterLevelDataLoadMixin.py)
- [Original Data source](https://www.arcgis.com/apps/dashboards/2cffe83c9ff5497d97375498bdf3ff38)

🇱🇰 River water alerts: 🟡 Moraketiya — Alert
Source: Sri Lanka Irrigation Department https://www.irrigation.gov.lk
Repo: https://github.com/nuuuwan/lk_irrigation
## River Water Level Map

![River Water Level Map](images/map.png)

## Latest measurements

*There were **41** measurements in the last **1 hour**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-30 07:25:37 | Urawa (Nilwala Ganga) | 0.60 | 🟢 Normal | 0.000 |  |
| 2026-12-30 07:24:30 | Urawa (Nilwala Ganga) | 0.60 | 🟢 Normal | 0.000 |  |
| 2026-12-30 07:23:36 | Thaldena (Mahaweli Ganga) | 1.67 | 🟢 Normal | -0.095 |  |
| 2026-12-30 07:21:26 | Yaka Wewa (Ma Oya) | 0.64 | 🟢 Normal | 0.000 |  |
| 2026-12-30 07:18:32 | Norwood (Kelani Ganga) | 0.89 | 🟢 Normal | -0.010 |  |
| 2026-12-30 07:11:36 | Baddegama (Gin Ganga) | 1.54 | 🟢 Normal | 0.000 |  |
| 2026-12-30 07:09:57 | Peradeniya (Mahaweli Ganga) | 2.73 | 🟢 Normal | 0.299 | 🔺 Rising |
| 2026-12-30 07:09:45 | Putupaula (Kalu Ganga) | 0.75 | 🟢 Normal | 0.028 | 🔺 Rising |
| 2026-12-30 07:09:15 | Badalgama (Maha Oya) | 2.20 | 🟢 Normal | -0.009 |  |
| 2026-12-30 07:08:12 | Rathnapura (Kalu Ganga) | 2.22 | 🟢 Normal | 0.242 | 🔺 Rising |
| 2026-12-30 07:08:06 | Panadugama (Nilwala Ganga) | 3.40 | 🟢 Normal | 0.000 |  |
| 2026-12-30 07:07:50 | Ellagawa (Kalu Ganga) | 5.04 | 🟢 Normal | -0.040 |  |
| 2026-12-30 07:07:48 | Galgamuwa (Mee Oya) | 0.72 | 🟢 Normal | 0.000 |  |
| 2026-12-30 07:07:46 | Thanthirimale (Malwathu Oya) | 1.64 | 🟢 Normal | 0.012 | 🔺 Rising |
| 2026-12-30 07:07:41 | Moragaswewa (Deduru Oya) | 0.98 | 🟢 Normal | 0.018 | 🔺 Rising |
| 2026-12-30 07:07:09 | Siyambalanduwa (Heda Oya) | 2.62 | 🟢 Normal | -0.233 |  |
| 2026-12-30 07:05:22 | Dunamale (Aththanagalu Oya) | 1.75 | 🟢 Normal | -0.077 |  |
| 2026-12-30 07:04:49 | Kalawellawa (Millakanda) (Kalu Ganga) | 2.60 | 🟢 Normal | -0.010 |  |
| 2026-12-30 07:04:46 | Manampitiya (Mahaweli Ganga) | 2.28 | 🟢 Normal | 0.269 | 🔺 Rising |
| 2026-12-30 07:04:39 | Horowpothana (Yan Oya) | 2.65 | 🟢 Normal | 0.020 | 🔺 Rising |
| 2026-12-30 07:04:36 | Padiyathalawa (Maduru Oya) | 1.15 | 🟢 Normal | 0.011 | 🔺 Rising |
| 2026-12-30 07:04:34 | Glencourse (Kelani Ganga) | 10.45 | 🟢 Normal | -0.060 |  |
| 2026-12-30 07:04:25 | Hanwella (Kelani Ganga) | 2.19 | 🟢 Normal | -0.010 |  |
| 2026-12-30 07:04:16 | Thawalama (Gin Ganga) | 1.66 | 🟢 Normal | 0.000 |  |
| 2026-12-30 07:03:37 | Moraketiya (Walawe Ganga) | 3.18 | 🟡 Alert | -0.020 |  |
| 2026-12-30 07:03:36 | Holombuwa (Kelani Ganga) | 0.70 | 🟢 Normal | 0.036 | 🔺 Rising |
| 2026-12-30 07:03:29 | Magura (Kalu Ganga) | 1.85 | 🟢 Normal | -0.068 |  |
| 2026-12-30 07:03:28 | Thalgahagoda (Nilwala Ganga) | 0.60 | 🟢 Normal | 0.020 | 🔺 Rising |
| 2026-12-30 07:03:24 | Giriulla (Maha Oya) | 1.68 | 🟢 Normal | 0.550 | 🔺 Rising |
| 2026-12-30 07:02:24 | Katharagama (Menik Ganga) | 0.30 | 🟢 Normal | 0.033 | 🔺 Rising |
| 2026-12-30 07:02:23 | Deraniyagala (Kelani Ganga) | 0.52 | 🟢 Normal | -0.113 |  |
| 2026-12-30 07:02:07 | Wellawaya (Kirindi Oya) | 1.93 | 🟢 Normal | -0.147 |  |
| 2026-12-30 07:01:59 | Weraganthota (Mahaweli Ganga) | 0.54 | 🟢 Normal | -0.299 |  |
| 2026-12-30 07:01:48 | Nakkala (Kumbukkan Oya) | 2.44 | 🟢 Normal | 0.000 |  |
| 2026-12-30 07:01:47 | Nakkala (Kumbukkan Oya) | 2.44 | 🟢 Normal | 0.000 |  |
| 2026-12-30 07:01:43 | Nagalagam Street (Kelani Ganga) | 0.55 | 🟢 Normal | -0.034 |  |
| 2026-12-30 07:01:36 | Pitabeddara (Nilwala Ganga) | 0.78 | 🟢 Normal | 0.021 | 🔺 Rising |
| 2026-12-30 07:01:36 | Kithulgala (Kelani Ganga) | 1.66 | 🟢 Normal | -0.020 |  |
| 2026-12-30 07:01:23 | Nawalapitiya (Mahaweli Ganga) | 1.35 | 🟢 Normal | -0.063 |  |
| 2026-12-30 07:01:19 | Kuda Oya (Kirindi Oya) | 2.93 | 🟢 Normal | 0.031 | 🔺 Rising |
| 2026-12-30 07:01:13 | Thanamalwila (Kirindi Oya) | 2.85 | 🟢 Normal | 0.296 | 🔺 Rising |

## Latest by Station

*⌛ = Latest measurement is older than **24 hours**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-30 07:03:37 | Moraketiya (Walawe Ganga) | 3.18 | 🟡 Alert | -0.020 |  |
| 2026-12-30 07:03:24 | Giriulla (Maha Oya) | 1.68 | 🟢 Normal | 0.550 | 🔺 Rising |
| 2026-12-30 07:09:57 | Peradeniya (Mahaweli Ganga) | 2.73 | 🟢 Normal | 0.299 | 🔺 Rising |
| 2026-12-30 07:01:13 | Thanamalwila (Kirindi Oya) | 2.85 | 🟢 Normal | 0.296 | 🔺 Rising |
| 2026-12-30 07:04:46 | Manampitiya (Mahaweli Ganga) | 2.28 | 🟢 Normal | 0.269 | 🔺 Rising |
| 2026-12-30 07:08:12 | Rathnapura (Kalu Ganga) | 2.22 | 🟢 Normal | 0.242 | 🔺 Rising |
| 2026-12-30 07:03:36 | Holombuwa (Kelani Ganga) | 0.70 | 🟢 Normal | 0.036 | 🔺 Rising |
| 2026-12-30 07:02:24 | Katharagama (Menik Ganga) | 0.30 | 🟢 Normal | 0.033 | 🔺 Rising |
| 2026-12-30 07:01:19 | Kuda Oya (Kirindi Oya) | 2.93 | 🟢 Normal | 0.031 | 🔺 Rising |
| 2026-12-30 07:09:45 | Putupaula (Kalu Ganga) | 0.75 | 🟢 Normal | 0.028 | 🔺 Rising |
| 2026-12-30 07:01:36 | Pitabeddara (Nilwala Ganga) | 0.78 | 🟢 Normal | 0.021 | 🔺 Rising |
| 2026-12-30 07:04:39 | Horowpothana (Yan Oya) | 2.65 | 🟢 Normal | 0.020 | 🔺 Rising |
| 2026-12-30 07:03:28 | Thalgahagoda (Nilwala Ganga) | 0.60 | 🟢 Normal | 0.020 | 🔺 Rising |
| 2026-12-30 07:07:41 | Moragaswewa (Deduru Oya) | 0.98 | 🟢 Normal | 0.018 | 🔺 Rising |
| 2026-12-30 07:07:46 | Thanthirimale (Malwathu Oya) | 1.64 | 🟢 Normal | 0.012 | 🔺 Rising |
| 2026-12-30 07:04:36 | Padiyathalawa (Maduru Oya) | 1.15 | 🟢 Normal | 0.011 | 🔺 Rising |
| 2026-12-30 07:01:48 | Nakkala (Kumbukkan Oya) | 2.44 | 🟢 Normal | 0.000 |  |
| 2026-12-30 07:21:26 | Yaka Wewa (Ma Oya) | 0.64 | 🟢 Normal | 0.000 |  |
| 2026-12-30 07:07:48 | Galgamuwa (Mee Oya) | 0.72 | 🟢 Normal | 0.000 |  |
| 2026-12-30 07:11:36 | Baddegama (Gin Ganga) | 1.54 | 🟢 Normal | 0.000 |  |
| 2026-12-30 07:08:06 | Panadugama (Nilwala Ganga) | 3.40 | 🟢 Normal | 0.000 |  |
| 2026-12-30 07:04:16 | Thawalama (Gin Ganga) | 1.66 | 🟢 Normal | 0.000 |  |
| 2026-12-30 07:25:37 | Urawa (Nilwala Ganga) | 0.60 | 🟢 Normal | 0.000 |  |
| 2026-12-30 07:09:15 | Badalgama (Maha Oya) | 2.20 | 🟢 Normal | -0.009 |  |
| 2026-12-30 07:04:25 | Hanwella (Kelani Ganga) | 2.19 | 🟢 Normal | -0.010 |  |
| 2026-12-30 07:18:32 | Norwood (Kelani Ganga) | 0.89 | 🟢 Normal | -0.010 |  |
| 2026-12-30 07:04:49 | Kalawellawa (Millakanda) (Kalu Ganga) | 2.60 | 🟢 Normal | -0.010 |  |
| 2026-12-30 07:01:36 | Kithulgala (Kelani Ganga) | 1.66 | 🟢 Normal | -0.020 |  |
| 2026-12-30 07:01:43 | Nagalagam Street (Kelani Ganga) | 0.55 | 🟢 Normal | -0.034 |  |
| 2026-12-30 07:07:50 | Ellagawa (Kalu Ganga) | 5.04 | 🟢 Normal | -0.040 |  |
| 2026-12-30 07:04:34 | Glencourse (Kelani Ganga) | 10.45 | 🟢 Normal | -0.060 |  |
| 2026-12-30 07:01:23 | Nawalapitiya (Mahaweli Ganga) | 1.35 | 🟢 Normal | -0.063 |  |
| 2026-12-30 07:03:29 | Magura (Kalu Ganga) | 1.85 | 🟢 Normal | -0.068 |  |
| 2026-12-30 07:05:22 | Dunamale (Aththanagalu Oya) | 1.75 | 🟢 Normal | -0.077 |  |
| 2026-12-30 07:23:36 | Thaldena (Mahaweli Ganga) | 1.67 | 🟢 Normal | -0.095 |  |
| 2026-12-30 07:02:23 | Deraniyagala (Kelani Ganga) | 0.52 | 🟢 Normal | -0.113 |  |
| 2026-12-30 07:02:07 | Wellawaya (Kirindi Oya) | 1.93 | 🟢 Normal | -0.147 |  |
| 2026-12-30 07:07:09 | Siyambalanduwa (Heda Oya) | 2.62 | 🟢 Normal | -0.233 |  |
| 2026-12-30 07:01:59 | Weraganthota (Mahaweli Ganga) | 0.54 | 🟢 Normal | -0.299 |  |

## River Water Level Charts by Station

### Moraketiya (Walawe Ganga)

![Moraketiya](images/stations/moraketiya.png)

### Giriulla (Maha Oya)

![Giriulla](images/stations/giriulla.png)

### Peradeniya (Mahaweli Ganga)

![Peradeniya](images/stations/peradeniya.png)

### Thanamalwila (Kirindi Oya)

![Thanamalwila](images/stations/thanamalwila.png)

### Manampitiya (Mahaweli Ganga)

![Manampitiya](images/stations/manampitiya.png)

### Rathnapura (Kalu Ganga)

![Rathnapura](images/stations/rathnapura.png)

### Holombuwa (Kelani Ganga)

![Holombuwa](images/stations/holombuwa.png)

### Katharagama (Menik Ganga)

![Katharagama](images/stations/katharagama.png)

### Kuda Oya (Kirindi Oya)

![Kuda Oya](images/stations/kuda-oya.png)

### Putupaula (Kalu Ganga)

![Putupaula](images/stations/putupaula.png)

### Pitabeddara (Nilwala Ganga)

![Pitabeddara](images/stations/pitabeddara.png)

### Horowpothana (Yan Oya)

![Horowpothana](images/stations/horowpothana.png)

### Thalgahagoda (Nilwala Ganga)

![Thalgahagoda](images/stations/thalgahagoda.png)

### Moragaswewa (Deduru Oya)

![Moragaswewa](images/stations/moragaswewa.png)

### Thanthirimale (Malwathu Oya)

![Thanthirimale](images/stations/thanthirimale.png)

### Padiyathalawa (Maduru Oya)

![Padiyathalawa](images/stations/padiyathalawa.png)

### Nakkala (Kumbukkan Oya)

![Nakkala](images/stations/nakkala.png)

### Yaka Wewa (Ma Oya)

![Yaka Wewa](images/stations/yaka-wewa.png)

### Galgamuwa (Mee Oya)

![Galgamuwa](images/stations/galgamuwa.png)

### Baddegama (Gin Ganga)

![Baddegama](images/stations/baddegama.png)

### Panadugama (Nilwala Ganga)

![Panadugama](images/stations/panadugama.png)

### Thawalama (Gin Ganga)

![Thawalama](images/stations/thawalama.png)

### Urawa (Nilwala Ganga)

![Urawa](images/stations/urawa.png)

### Badalgama (Maha Oya)

![Badalgama](images/stations/badalgama.png)

### Hanwella (Kelani Ganga)

![Hanwella](images/stations/hanwella.png)

### Norwood (Kelani Ganga)

![Norwood](images/stations/norwood.png)

### Kalawellawa (Millakanda) (Kalu Ganga)

![Kalawellawa (Millakanda)](images/stations/kalawellawa-(millakanda).png)

### Kithulgala (Kelani Ganga)

![Kithulgala](images/stations/kithulgala.png)

### Nagalagam Street (Kelani Ganga)

![Nagalagam Street](images/stations/nagalagam-street.png)

### Ellagawa (Kalu Ganga)

![Ellagawa](images/stations/ellagawa.png)

### Glencourse (Kelani Ganga)

![Glencourse](images/stations/glencourse.png)

### Nawalapitiya (Mahaweli Ganga)

![Nawalapitiya](images/stations/nawalapitiya.png)

### Magura (Kalu Ganga)

![Magura](images/stations/magura.png)

### Dunamale (Aththanagalu Oya)

![Dunamale](images/stations/dunamale.png)

### Thaldena (Mahaweli Ganga)

![Thaldena](images/stations/thaldena.png)

### Deraniyagala (Kelani Ganga)

![Deraniyagala](images/stations/deraniyagala.png)

### Wellawaya (Kirindi Oya)

![Wellawaya](images/stations/wellawaya.png)

### Siyambalanduwa (Heda Oya)

![Siyambalanduwa](images/stations/siyambalanduwa.png)

### Weraganthota (Mahaweli Ganga)

![Weraganthota](images/stations/weraganthota.png)

![Maintainer](https://img.shields.io/badge/maintainer-nuuuwan-red)
![MadeWith](https://img.shields.io/badge/made_with-python-blue)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)