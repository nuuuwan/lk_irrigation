# lk_irrigation 🇱🇰

![Status: Live](https://img.shields.io/badge/status-live-brightgreen)
![LastUpdated](https://img.shields.io/badge/last_updated-2026--12--15_02:34:18-green)

Realtime Data about *River Water Levels* in Sri Lanka, from the [Irrigation Deptartment](https://www.irrigation.gov.lk)'s [Hydrology and Disaster Management](https://www.irrigation.gov.lk/web/index.php?option=com_content&view=article&id=27&Itemid=128&lang=en) Division.

- [Complete Dataset](data/rwlds) with **342,802 measurements** from **39** stations.
- [Scrape and load logic](src/lk_irrigation/rwld/RiverWaterLevelDataLoadMixin.py)
- [Original Data source](https://www.arcgis.com/apps/dashboards/2cffe83c9ff5497d97375498bdf3ff38)

🇱🇰 River water alerts: 🟠 Urawa — Minor Flood; 🟡 Manampitiya — Alert
Source: Sri Lanka Irrigation Department https://www.irrigation.gov.lk
Repo: https://github.com/nuuuwan/lk_irrigation
## River Water Level Map

![River Water Level Map](images/map.png)

## Latest measurements

*There were **31** measurements in the last **1 hour**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-15 02:34:18 | Dunamale (Aththanagalu Oya) | 2.10 | 🟢 Normal | 0.191 | 🔺 Rising |
| 2026-12-15 02:25:56 | Horowpothana (Yan Oya) | 2.49 | 🟢 Normal | 0.000 |  |
| 2026-12-15 02:16:03 | Panadugama (Nilwala Ganga) | 3.96 | 🟢 Normal | 0.607 | 🔺 Rising |
| 2026-12-15 02:08:39 | Nagalagam Street (Kelani Ganga) | 0.52 | 🟢 Normal | 0.088 | 🔺 Rising |
| 2026-12-15 02:07:30 | Baddegama (Gin Ganga) | 2.26 | 🟢 Normal | 3.789 | 🔺 Rising |
| 2026-12-15 02:07:22 | Thanamalwila (Kirindi Oya) | 1.97 | 🟢 Normal | 0.145 | 🔺 Rising |
| 2026-12-15 02:07:11 | Baddegama (Gin Ganga) | 2.24 | 🟢 Normal | 3.789 | 🔺 Rising |
| 2026-12-15 02:06:08 | Katharagama (Menik Ganga) | 0.23 | 🟢 Normal | 0.132 | 🔺 Rising |
| 2026-12-15 02:05:19 | Deraniyagala (Kelani Ganga) | 2.43 | 🟢 Normal | -88.714 |  |
| 2026-12-15 02:04:57 | Kalawellawa (Millakanda) (Kalu Ganga) | 2.95 | 🟢 Normal | 0.000 |  |
| 2026-12-15 02:04:51 | Deraniyagala (Kelani Ganga) | 3.12 | 🟢 Normal | -88.714 |  |
| 2026-12-15 02:04:43 | Holombuwa (Kelani Ganga) | 1.78 | 🟢 Normal | -0.352 |  |
| 2026-12-15 02:04:22 | Giriulla (Maha Oya) | 2.53 | 🟢 Normal | 0.444 | 🔺 Rising |
| 2026-12-15 02:03:55 | Manampitiya (Mahaweli Ganga) | 3.16 | 🟡 Alert | -0.069 |  |
| 2026-12-15 02:03:26 | Padiyathalawa (Maduru Oya) | 1.18 | 🟢 Normal | 0.000 |  |
| 2026-12-15 02:03:24 | Norwood (Kelani Ganga) | 0.87 | 🟢 Normal | 0.000 |  |
| 2026-12-15 02:03:19 | Moraketiya (Walawe Ganga) | 1.90 | 🟢 Normal | 0.019 | 🔺 Rising |
| 2026-12-15 02:03:08 | Badalgama (Maha Oya) | 3.13 | 🟢 Normal | -0.010 |  |
| 2026-12-15 02:03:06 | Kithulgala (Kelani Ganga) | 2.05 | 🟢 Normal | -0.134 |  |
| 2026-12-15 02:02:43 | Nawalapitiya (Mahaweli Ganga) | 1.34 | 🟢 Normal | 0.000 |  |
| 2026-12-15 02:02:28 | Siyambalanduwa (Heda Oya) | 1.10 | 🟢 Normal | -0.020 |  |
| 2026-12-15 02:02:27 | Hanwella (Kelani Ganga) | 2.42 | 🟢 Normal | 0.406 | 🔺 Rising |
| 2026-12-15 02:02:19 | Peradeniya (Mahaweli Ganga) | 3.50 | 🟢 Normal | -0.048 |  |
| 2026-12-15 02:02:16 | Pitabeddara (Nilwala Ganga) | 3.60 | 🟢 Normal | 0.163 | 🔺 Rising |
| 2026-12-15 02:02:05 | Moragaswewa (Deduru Oya) | 3.88 | 🟢 Normal | -0.020 |  |
| 2026-12-15 02:01:58 | Thawalama (Gin Ganga) | 1.74 | 🟢 Normal | -0.010 |  |
| 2026-12-15 02:01:55 | Ellagawa (Kalu Ganga) | 5.50 | 🟢 Normal | 0.101 | 🔺 Rising |
| 2026-12-15 02:01:50 | Yaka Wewa (Ma Oya) | 0.57 | 🟢 Normal | 0.000 |  |
| 2026-12-15 02:01:37 | Glencourse (Kelani Ganga) | 12.05 | 🟢 Normal | 0.508 | 🔺 Rising |
| 2026-12-15 02:01:05 | Nakkala (Kumbukkan Oya) | 1.85 | 🟢 Normal | 0.000 |  |
| 2026-12-15 02:00:10 | Thaldena (Mahaweli Ganga) | 0.98 | 🟢 Normal | -0.020 |  |

## Latest by Station

*⌛ = Latest measurement is older than **24 hours**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-15 00:03:50 | Urawa (Nilwala Ganga) | 4.81 | 🟠 Minor Flood | 0.012 | 🔺 Rising |
| 2026-12-15 02:03:55 | Manampitiya (Mahaweli Ganga) | 3.16 | 🟡 Alert | -0.069 |  |
| 2026-12-15 02:07:30 | Baddegama (Gin Ganga) | 2.26 | 🟢 Normal | 3.789 | 🔺 Rising |
| 2026-12-15 02:16:03 | Panadugama (Nilwala Ganga) | 3.96 | 🟢 Normal | 0.607 | 🔺 Rising |
| 2026-12-15 01:02:31 | Rathnapura (Kalu Ganga) | 3.56 | 🟢 Normal | 0.558 | 🔺 Rising |
| 2026-12-15 02:01:37 | Glencourse (Kelani Ganga) | 12.05 | 🟢 Normal | 0.508 | 🔺 Rising |
| 2026-12-15 02:04:22 | Giriulla (Maha Oya) | 2.53 | 🟢 Normal | 0.444 | 🔺 Rising |
| 2026-12-15 02:02:27 | Hanwella (Kelani Ganga) | 2.42 | 🟢 Normal | 0.406 | 🔺 Rising |
| 2026-12-15 01:05:49 | Kuda Oya (Kirindi Oya) | 1.89 | 🟢 Normal | 0.233 | 🔺 Rising |
| 2026-12-15 02:34:18 | Dunamale (Aththanagalu Oya) | 2.10 | 🟢 Normal | 0.191 | 🔺 Rising |
| 2026-12-15 02:02:16 | Pitabeddara (Nilwala Ganga) | 3.60 | 🟢 Normal | 0.163 | 🔺 Rising |
| 2026-12-15 02:07:22 | Thanamalwila (Kirindi Oya) | 1.97 | 🟢 Normal | 0.145 | 🔺 Rising |
| 2026-12-15 02:06:08 | Katharagama (Menik Ganga) | 0.23 | 🟢 Normal | 0.132 | 🔺 Rising |
| 2026-12-15 02:01:55 | Ellagawa (Kalu Ganga) | 5.50 | 🟢 Normal | 0.101 | 🔺 Rising |
| 2026-12-15 02:08:39 | Nagalagam Street (Kelani Ganga) | 0.52 | 🟢 Normal | 0.088 | 🔺 Rising |
| 2026-12-14 18:02:01 | Weraganthota (Mahaweli Ganga) | -0.72 | 🟢 Normal | 0.081 | 🔺 Rising |
| 2026-12-15 01:19:11 | Thalgahagoda (Nilwala Ganga) | 0.56 | 🟢 Normal | 0.080 | 🔺 Rising |
| 2026-12-15 00:04:20 | Putupaula (Kalu Ganga) | 0.56 | 🟢 Normal | 0.039 | 🔺 Rising |
| 2026-12-15 02:03:19 | Moraketiya (Walawe Ganga) | 1.90 | 🟢 Normal | 0.019 | 🔺 Rising |
| 2026-12-15 02:01:05 | Nakkala (Kumbukkan Oya) | 1.85 | 🟢 Normal | 0.000 |  |
| 2026-12-15 02:02:43 | Nawalapitiya (Mahaweli Ganga) | 1.34 | 🟢 Normal | 0.000 |  |
| 2026-12-15 02:01:50 | Yaka Wewa (Ma Oya) | 0.57 | 🟢 Normal | 0.000 |  |
| 2026-12-15 02:25:56 | Horowpothana (Yan Oya) | 2.49 | 🟢 Normal | 0.000 |  |
| 2026-12-14 18:04:34 | Galgamuwa (Mee Oya) | 1.10 | 🟢 Normal | 0.000 |  |
| 2026-12-15 02:03:24 | Norwood (Kelani Ganga) | 0.87 | 🟢 Normal | 0.000 |  |
| 2026-12-15 02:03:26 | Padiyathalawa (Maduru Oya) | 1.18 | 🟢 Normal | 0.000 |  |
| 2026-12-14 18:01:49 | Thanthirimale (Malwathu Oya) | 2.50 | 🟢 Normal | 0.000 |  |
| 2026-12-15 02:04:57 | Kalawellawa (Millakanda) (Kalu Ganga) | 2.95 | 🟢 Normal | 0.000 |  |
| 2026-12-15 02:01:58 | Thawalama (Gin Ganga) | 1.74 | 🟢 Normal | -0.010 |  |
| 2026-12-15 02:03:08 | Badalgama (Maha Oya) | 3.13 | 🟢 Normal | -0.010 |  |
| 2026-12-15 02:02:05 | Moragaswewa (Deduru Oya) | 3.88 | 🟢 Normal | -0.020 |  |
| 2026-12-15 02:02:28 | Siyambalanduwa (Heda Oya) | 1.10 | 🟢 Normal | -0.020 |  |
| 2026-12-15 02:00:10 | Thaldena (Mahaweli Ganga) | 0.98 | 🟢 Normal | -0.020 |  |
| 2026-12-15 01:04:12 | Magura (Kalu Ganga) | 1.89 | 🟢 Normal | -0.021 |  |
| 2026-12-15 02:02:19 | Peradeniya (Mahaweli Ganga) | 3.50 | 🟢 Normal | -0.048 |  |
| 2026-12-15 01:04:18 | Wellawaya (Kirindi Oya) | 1.91 | 🟢 Normal | -0.049 |  |
| 2026-12-15 02:03:06 | Kithulgala (Kelani Ganga) | 2.05 | 🟢 Normal | -0.134 |  |
| 2026-12-15 02:04:43 | Holombuwa (Kelani Ganga) | 1.78 | 🟢 Normal | -0.352 |  |
| 2026-12-15 02:05:19 | Deraniyagala (Kelani Ganga) | 2.43 | 🟢 Normal | -88.714 |  |

## River Water Level Charts by Station

### Urawa (Nilwala Ganga)

![Urawa](images/stations/urawa.png)

### Manampitiya (Mahaweli Ganga)

![Manampitiya](images/stations/manampitiya.png)

### Baddegama (Gin Ganga)

![Baddegama](images/stations/baddegama.png)

### Panadugama (Nilwala Ganga)

![Panadugama](images/stations/panadugama.png)

### Rathnapura (Kalu Ganga)

![Rathnapura](images/stations/rathnapura.png)

### Glencourse (Kelani Ganga)

![Glencourse](images/stations/glencourse.png)

### Giriulla (Maha Oya)

![Giriulla](images/stations/giriulla.png)

### Hanwella (Kelani Ganga)

![Hanwella](images/stations/hanwella.png)

### Kuda Oya (Kirindi Oya)

![Kuda Oya](images/stations/kuda-oya.png)

### Dunamale (Aththanagalu Oya)

![Dunamale](images/stations/dunamale.png)

### Pitabeddara (Nilwala Ganga)

![Pitabeddara](images/stations/pitabeddara.png)

### Thanamalwila (Kirindi Oya)

![Thanamalwila](images/stations/thanamalwila.png)

### Katharagama (Menik Ganga)

![Katharagama](images/stations/katharagama.png)

### Ellagawa (Kalu Ganga)

![Ellagawa](images/stations/ellagawa.png)

### Nagalagam Street (Kelani Ganga)

![Nagalagam Street](images/stations/nagalagam-street.png)

### Weraganthota (Mahaweli Ganga)

![Weraganthota](images/stations/weraganthota.png)

### Thalgahagoda (Nilwala Ganga)

![Thalgahagoda](images/stations/thalgahagoda.png)

### Putupaula (Kalu Ganga)

![Putupaula](images/stations/putupaula.png)

### Moraketiya (Walawe Ganga)

![Moraketiya](images/stations/moraketiya.png)

### Nakkala (Kumbukkan Oya)

![Nakkala](images/stations/nakkala.png)

### Nawalapitiya (Mahaweli Ganga)

![Nawalapitiya](images/stations/nawalapitiya.png)

### Yaka Wewa (Ma Oya)

![Yaka Wewa](images/stations/yaka-wewa.png)

### Horowpothana (Yan Oya)

![Horowpothana](images/stations/horowpothana.png)

### Galgamuwa (Mee Oya)

![Galgamuwa](images/stations/galgamuwa.png)

### Norwood (Kelani Ganga)

![Norwood](images/stations/norwood.png)

### Padiyathalawa (Maduru Oya)

![Padiyathalawa](images/stations/padiyathalawa.png)

### Thanthirimale (Malwathu Oya)

![Thanthirimale](images/stations/thanthirimale.png)

### Kalawellawa (Millakanda) (Kalu Ganga)

![Kalawellawa (Millakanda)](images/stations/kalawellawa-(millakanda).png)

### Thawalama (Gin Ganga)

![Thawalama](images/stations/thawalama.png)

### Badalgama (Maha Oya)

![Badalgama](images/stations/badalgama.png)

### Moragaswewa (Deduru Oya)

![Moragaswewa](images/stations/moragaswewa.png)

### Siyambalanduwa (Heda Oya)

![Siyambalanduwa](images/stations/siyambalanduwa.png)

### Thaldena (Mahaweli Ganga)

![Thaldena](images/stations/thaldena.png)

### Magura (Kalu Ganga)

![Magura](images/stations/magura.png)

### Peradeniya (Mahaweli Ganga)

![Peradeniya](images/stations/peradeniya.png)

### Wellawaya (Kirindi Oya)

![Wellawaya](images/stations/wellawaya.png)

### Kithulgala (Kelani Ganga)

![Kithulgala](images/stations/kithulgala.png)

### Holombuwa (Kelani Ganga)

![Holombuwa](images/stations/holombuwa.png)

### Deraniyagala (Kelani Ganga)

![Deraniyagala](images/stations/deraniyagala.png)

![Maintainer](https://img.shields.io/badge/maintainer-nuuuwan-red)
![MadeWith](https://img.shields.io/badge/made_with-python-blue)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)