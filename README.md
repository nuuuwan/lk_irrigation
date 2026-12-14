# lk_irrigation 🇱🇰

![Status: Live](https://img.shields.io/badge/status-live-brightgreen)
![LastUpdated](https://img.shields.io/badge/last_updated-2026--12--15_01:03:23-green)

Realtime Data about *River Water Levels* in Sri Lanka, from the [Irrigation Deptartment](https://www.irrigation.gov.lk)'s [Hydrology and Disaster Management](https://www.irrigation.gov.lk/web/index.php?option=com_content&view=article&id=27&Itemid=128&lang=en) Division.

- [Complete Dataset](data/rwlds) with **342,757 measurements** from **39** stations.
- [Scrape and load logic](src/lk_irrigation/rwld/RiverWaterLevelDataLoadMixin.py)
- [Original Data source](https://www.arcgis.com/apps/dashboards/2cffe83c9ff5497d97375498bdf3ff38)

🇱🇰 River water alerts: 🟠 Urawa — Minor Flood; 🟡 Manampitiya — Alert
Source: Sri Lanka Irrigation Department https://www.irrigation.gov.lk
Repo: https://github.com/nuuuwan/lk_irrigation
## River Water Level Map

![River Water Level Map](images/map.png)

## Latest measurements

*There were **19** measurements in the last **1 hour**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-15 01:03:23 | Pitabeddara (Nilwala Ganga) | 3.44 | 🟢 Normal | 0.344 | 🔺 Rising |
| 2026-12-15 01:03:10 | Kalawellawa (Millakanda) (Kalu Ganga) | 2.95 | 🟢 Normal | 0.000 |  |
| 2026-12-15 01:03:07 | Badalgama (Maha Oya) | 3.14 | 🟢 Normal | -0.010 |  |
| 2026-12-15 01:02:56 | Padiyathalawa (Maduru Oya) | 1.18 | 🟢 Normal | 0.000 |  |
| 2026-12-15 01:02:53 | Siyambalanduwa (Heda Oya) | 1.12 | 🟢 Normal | -0.030 |  |
| 2026-12-15 01:02:49 | Manampitiya (Mahaweli Ganga) | 3.23 | 🟡 Alert | -0.021 |  |
| 2026-12-15 01:02:34 | Glencourse (Kelani Ganga) | 11.55 | 🟢 Normal | 0.496 | 🔺 Rising |
| 2026-12-15 01:02:31 | Rathnapura (Kalu Ganga) | 3.56 | 🟢 Normal | 0.558 | 🔺 Rising |
| 2026-12-15 01:02:29 | Nakkala (Kumbukkan Oya) | 1.85 | 🟢 Normal | -0.049 |  |
| 2026-12-15 01:02:26 | Ellagawa (Kalu Ganga) | 5.40 | 🟢 Normal | 0.131 | 🔺 Rising |
| 2026-12-15 01:02:17 | Norwood (Kelani Ganga) | 0.87 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-15 01:01:57 | Nawalapitiya (Mahaweli Ganga) | 1.34 | 🟢 Normal | -0.010 |  |
| 2026-12-15 01:01:41 | Yaka Wewa (Ma Oya) | 0.57 | 🟢 Normal | 0.000 |  |
| 2026-12-15 01:01:34 | Thawalama (Gin Ganga) | 1.75 | 🟢 Normal | 0.000 |  |
| 2026-12-15 01:01:24 | Thaldena (Mahaweli Ganga) | 1.00 | 🟢 Normal | 0.000 |  |
| 2026-12-15 01:01:24 | Moragaswewa (Deduru Oya) | 3.90 | 🟢 Normal | 0.000 |  |
| 2026-12-15 01:00:11 | Moraketiya (Walawe Ganga) | 1.88 | 🟢 Normal | 0.000 |  |
| 2026-12-15 01:00:08 | Peradeniya (Mahaweli Ganga) | 3.55 | 🟢 Normal | 0.041 | 🔺 Rising |
| 2026-12-15 00:48:08 | Horowpothana (Yan Oya) | 2.49 | 🟢 Normal | 0.000 |  |

## Latest by Station

*⌛ = Latest measurement is older than **24 hours**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-15 00:03:50 | Urawa (Nilwala Ganga) | 4.81 | 🟠 Minor Flood | 0.012 | 🔺 Rising |
| 2026-12-15 01:02:49 | Manampitiya (Mahaweli Ganga) | 3.23 | 🟡 Alert | -0.021 |  |
| 2026-12-15 01:02:31 | Rathnapura (Kalu Ganga) | 3.56 | 🟢 Normal | 0.558 | 🔺 Rising |
| 2026-12-15 01:02:34 | Glencourse (Kelani Ganga) | 11.55 | 🟢 Normal | 0.496 | 🔺 Rising |
| 2026-12-15 00:04:40 | Deraniyagala (Kelani Ganga) | 3.58 | 🟢 Normal | 0.412 | 🔺 Rising |
| 2026-12-15 01:03:23 | Pitabeddara (Nilwala Ganga) | 3.44 | 🟢 Normal | 0.344 | 🔺 Rising |
| 2026-12-15 00:08:13 | Thanamalwila (Kirindi Oya) | 1.28 | 🟢 Normal | 0.313 | 🔺 Rising |
| 2026-12-15 00:04:01 | Kuda Oya (Kirindi Oya) | 1.65 | 🟢 Normal | 0.145 | 🔺 Rising |
| 2026-12-15 01:02:26 | Ellagawa (Kalu Ganga) | 5.40 | 🟢 Normal | 0.131 | 🔺 Rising |
| 2026-12-15 00:03:27 | Dunamale (Aththanagalu Oya) | 1.62 | 🟢 Normal | 0.100 | 🔺 Rising |
| 2026-12-14 18:02:01 | Weraganthota (Mahaweli Ganga) | -0.72 | 🟢 Normal | 0.081 | 🔺 Rising |
| 2026-12-15 00:10:08 | Hanwella (Kelani Ganga) | 1.82 | 🟢 Normal | 0.072 | 🔺 Rising |
| 2026-12-15 00:07:58 | Baddegama (Gin Ganga) | 2.20 | 🟢 Normal | 0.070 | 🔺 Rising |
| 2026-12-15 00:06:02 | Nagalagam Street (Kelani Ganga) | 0.37 | 🟢 Normal | 0.058 | 🔺 Rising |
| 2026-12-15 00:04:06 | Giriulla (Maha Oya) | 1.98 | 🟢 Normal | 0.052 | 🔺 Rising |
| 2026-12-15 01:00:08 | Peradeniya (Mahaweli Ganga) | 3.55 | 🟢 Normal | 0.041 | 🔺 Rising |
| 2026-12-15 00:04:20 | Putupaula (Kalu Ganga) | 0.56 | 🟢 Normal | 0.039 | 🔺 Rising |
| 2026-12-15 00:04:54 | Katharagama (Menik Ganga) | -0.03 | 🟢 Normal | 0.039 | 🔺 Rising |
| 2026-12-15 00:11:00 | Holombuwa (Kelani Ganga) | 2.05 | 🟢 Normal | 0.018 | 🔺 Rising |
| 2026-12-15 01:02:17 | Norwood (Kelani Ganga) | 0.87 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-15 00:03:37 | Wellawaya (Kirindi Oya) | 1.96 | 🟢 Normal | 0.000 |  |
| 2026-12-15 01:01:24 | Moragaswewa (Deduru Oya) | 3.90 | 🟢 Normal | 0.000 |  |
| 2026-12-15 01:01:41 | Yaka Wewa (Ma Oya) | 0.57 | 🟢 Normal | 0.000 |  |
| 2026-12-15 00:48:08 | Horowpothana (Yan Oya) | 2.49 | 🟢 Normal | 0.000 |  |
| 2026-12-14 18:04:34 | Galgamuwa (Mee Oya) | 1.10 | 🟢 Normal | 0.000 |  |
| 2026-12-15 01:02:56 | Padiyathalawa (Maduru Oya) | 1.18 | 🟢 Normal | 0.000 |  |
| 2026-12-15 01:00:11 | Moraketiya (Walawe Ganga) | 1.88 | 🟢 Normal | 0.000 |  |
| 2026-12-15 01:01:24 | Thaldena (Mahaweli Ganga) | 1.00 | 🟢 Normal | 0.000 |  |
| 2026-12-14 18:01:49 | Thanthirimale (Malwathu Oya) | 2.50 | 🟢 Normal | 0.000 |  |
| 2026-12-15 01:01:34 | Thawalama (Gin Ganga) | 1.75 | 🟢 Normal | 0.000 |  |
| 2026-12-15 01:03:10 | Kalawellawa (Millakanda) (Kalu Ganga) | 2.95 | 🟢 Normal | 0.000 |  |
| 2026-12-15 01:03:07 | Badalgama (Maha Oya) | 3.14 | 🟢 Normal | -0.010 |  |
| 2026-12-15 00:03:25 | Panadugama (Nilwala Ganga) | 3.24 | 🟢 Normal | -0.010 |  |
| 2026-12-15 01:01:57 | Nawalapitiya (Mahaweli Ganga) | 1.34 | 🟢 Normal | -0.010 |  |
| 2026-12-14 23:08:31 | Thalgahagoda (Nilwala Ganga) | 0.54 | 🟢 Normal | -0.016 |  |
| 2026-12-15 00:07:28 | Magura (Kalu Ganga) | 1.91 | 🟢 Normal | -0.020 |  |
| 2026-12-15 00:02:15 | Kithulgala (Kelani Ganga) | 1.85 | 🟢 Normal | -0.020 |  |
| 2026-12-15 01:02:53 | Siyambalanduwa (Heda Oya) | 1.12 | 🟢 Normal | -0.030 |  |
| 2026-12-15 01:02:29 | Nakkala (Kumbukkan Oya) | 1.85 | 🟢 Normal | -0.049 |  |

## River Water Level Charts by Station

### Urawa (Nilwala Ganga)

![Urawa](images/stations/urawa.png)

### Manampitiya (Mahaweli Ganga)

![Manampitiya](images/stations/manampitiya.png)

### Rathnapura (Kalu Ganga)

![Rathnapura](images/stations/rathnapura.png)

### Glencourse (Kelani Ganga)

![Glencourse](images/stations/glencourse.png)

### Deraniyagala (Kelani Ganga)

![Deraniyagala](images/stations/deraniyagala.png)

### Pitabeddara (Nilwala Ganga)

![Pitabeddara](images/stations/pitabeddara.png)

### Thanamalwila (Kirindi Oya)

![Thanamalwila](images/stations/thanamalwila.png)

### Kuda Oya (Kirindi Oya)

![Kuda Oya](images/stations/kuda-oya.png)

### Ellagawa (Kalu Ganga)

![Ellagawa](images/stations/ellagawa.png)

### Dunamale (Aththanagalu Oya)

![Dunamale](images/stations/dunamale.png)

### Weraganthota (Mahaweli Ganga)

![Weraganthota](images/stations/weraganthota.png)

### Hanwella (Kelani Ganga)

![Hanwella](images/stations/hanwella.png)

### Baddegama (Gin Ganga)

![Baddegama](images/stations/baddegama.png)

### Nagalagam Street (Kelani Ganga)

![Nagalagam Street](images/stations/nagalagam-street.png)

### Giriulla (Maha Oya)

![Giriulla](images/stations/giriulla.png)

### Peradeniya (Mahaweli Ganga)

![Peradeniya](images/stations/peradeniya.png)

### Putupaula (Kalu Ganga)

![Putupaula](images/stations/putupaula.png)

### Katharagama (Menik Ganga)

![Katharagama](images/stations/katharagama.png)

### Holombuwa (Kelani Ganga)

![Holombuwa](images/stations/holombuwa.png)

### Norwood (Kelani Ganga)

![Norwood](images/stations/norwood.png)

### Wellawaya (Kirindi Oya)

![Wellawaya](images/stations/wellawaya.png)

### Moragaswewa (Deduru Oya)

![Moragaswewa](images/stations/moragaswewa.png)

### Yaka Wewa (Ma Oya)

![Yaka Wewa](images/stations/yaka-wewa.png)

### Horowpothana (Yan Oya)

![Horowpothana](images/stations/horowpothana.png)

### Galgamuwa (Mee Oya)

![Galgamuwa](images/stations/galgamuwa.png)

### Padiyathalawa (Maduru Oya)

![Padiyathalawa](images/stations/padiyathalawa.png)

### Moraketiya (Walawe Ganga)

![Moraketiya](images/stations/moraketiya.png)

### Thaldena (Mahaweli Ganga)

![Thaldena](images/stations/thaldena.png)

### Thanthirimale (Malwathu Oya)

![Thanthirimale](images/stations/thanthirimale.png)

### Thawalama (Gin Ganga)

![Thawalama](images/stations/thawalama.png)

### Kalawellawa (Millakanda) (Kalu Ganga)

![Kalawellawa (Millakanda)](images/stations/kalawellawa-(millakanda).png)

### Badalgama (Maha Oya)

![Badalgama](images/stations/badalgama.png)

### Panadugama (Nilwala Ganga)

![Panadugama](images/stations/panadugama.png)

### Nawalapitiya (Mahaweli Ganga)

![Nawalapitiya](images/stations/nawalapitiya.png)

### Thalgahagoda (Nilwala Ganga)

![Thalgahagoda](images/stations/thalgahagoda.png)

### Magura (Kalu Ganga)

![Magura](images/stations/magura.png)

### Kithulgala (Kelani Ganga)

![Kithulgala](images/stations/kithulgala.png)

### Siyambalanduwa (Heda Oya)

![Siyambalanduwa](images/stations/siyambalanduwa.png)

### Nakkala (Kumbukkan Oya)

![Nakkala](images/stations/nakkala.png)

![Maintainer](https://img.shields.io/badge/maintainer-nuuuwan-red)
![MadeWith](https://img.shields.io/badge/made_with-python-blue)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)