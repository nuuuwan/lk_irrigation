# lk_irrigation 🇱🇰

![Status: Live](https://img.shields.io/badge/status-live-brightgreen)
![LastUpdated](https://img.shields.io/badge/last_updated-2026--12--27_03:21:23-green)

Realtime Data about *River Water Levels* in Sri Lanka, from the [Irrigation Deptartment](https://www.irrigation.gov.lk)'s [Hydrology and Disaster Management](https://www.irrigation.gov.lk/web/index.php?option=com_content&view=article&id=27&Itemid=128&lang=en) Division.

- [Complete Dataset](data/rwlds) with **353,594 measurements** from **39** stations.
- [Scrape and load logic](src/lk_irrigation/rwld/RiverWaterLevelDataLoadMixin.py)
- [Original Data source](https://www.arcgis.com/apps/dashboards/2cffe83c9ff5497d97375498bdf3ff38)

🇱🇰 River water alerts: 🟡 Manampitiya — Alert
Source: Sri Lanka Irrigation Department https://www.irrigation.gov.lk
Repo: https://github.com/nuuuwan/lk_irrigation
## River Water Level Map

![River Water Level Map](images/map.png)

## Latest measurements

*There were **40** measurements in the last **1 hour**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-27 03:21:23 | Thawalama (Gin Ganga) | 1.96 | 🟢 Normal | -0.104 |  |
| 2026-12-27 03:17:36 | Baddegama (Gin Ganga) | 1.56 | 🟢 Normal | -72.000 |  |
| 2026-12-27 03:17:35 | Baddegama (Gin Ganga) | 1.58 | 🟢 Normal | -72.000 |  |
| 2026-12-27 03:17:19 | Urawa (Nilwala Ganga) | 0.77 | 🟢 Normal | 0.000 |  |
| 2026-12-27 03:11:13 | Panadugama (Nilwala Ganga) | 3.93 | 🟢 Normal | -0.039 |  |
| 2026-12-27 03:10:35 | Norwood (Kelani Ganga) | 0.68 | 🟢 Normal | 0.000 |  |
| 2026-12-27 03:10:18 | Putupaula (Kalu Ganga) | 0.47 | 🟢 Normal | 0.290 | 🔺 Rising |
| 2026-12-27 03:10:07 | Glencourse (Kelani Ganga) | 9.00 | 🟢 Normal | 0.027 | 🔺 Rising |
| 2026-12-27 03:07:52 | Kalawellawa (Millakanda) (Kalu Ganga) | 3.85 | 🟢 Normal | 0.042 | 🔺 Rising |
| 2026-12-27 03:06:51 | Holombuwa (Kelani Ganga) | 0.52 | 🟢 Normal | 0.000 |  |
| 2026-12-27 03:06:13 | Kuda Oya (Kirindi Oya) | 1.44 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-27 03:05:52 | Hanwella (Kelani Ganga) | 0.66 | 🟢 Normal | 0.019 | 🔺 Rising |
| 2026-12-27 03:05:43 | Nagalagam Street (Kelani Ganga) | 0.58 | 🟢 Normal | 0.031 | 🔺 Rising |
| 2026-12-27 03:05:36 | Katharagama (Menik Ganga) | 0.28 | 🟢 Normal | 0.000 |  |
| 2026-12-27 03:05:22 | Thaldena (Mahaweli Ganga) | 0.91 | 🟢 Normal | 0.000 |  |
| 2026-12-27 03:05:21 | Thaldena (Mahaweli Ganga) | 0.91 | 🟢 Normal | 0.000 |  |
| 2026-12-27 03:05:18 | Horowpothana (Yan Oya) | 2.18 | 🟢 Normal | 0.000 |  |
| 2026-12-27 03:05:02 | Badalgama (Maha Oya) | 2.41 | 🟢 Normal | -0.010 |  |
| 2026-12-27 03:04:30 | Rathnapura (Kalu Ganga) | 2.05 | 🟢 Normal | -0.034 |  |
| 2026-12-27 03:04:22 | Manampitiya (Mahaweli Ganga) | 3.15 | 🟡 Alert | -0.020 |  |
| 2026-12-27 03:04:00 | Padiyathalawa (Maduru Oya) | 1.35 | 🟢 Normal | 0.000 |  |
| 2026-12-27 03:03:58 | Pitabeddara (Nilwala Ganga) | 1.14 | 🟢 Normal | 0.000 |  |
| 2026-12-27 03:03:35 | Dunamale (Aththanagalu Oya) | 0.92 | 🟢 Normal | 0.020 | 🔺 Rising |
| 2026-12-27 03:03:32 | Kithulgala (Kelani Ganga) | 1.55 | 🟢 Normal | 0.000 |  |
| 2026-12-27 03:03:15 | Thalgahagoda (Nilwala Ganga) | 0.78 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-27 03:03:02 | Giriulla (Maha Oya) | 1.21 | 🟢 Normal | -0.010 |  |
| 2026-12-27 03:03:00 | Nakkala (Kumbukkan Oya) | 1.53 | 🟢 Normal | -0.020 |  |
| 2026-12-27 03:02:46 | Magura (Kalu Ganga) | 1.86 | 🟢 Normal | -0.058 |  |
| 2026-12-27 03:02:43 | Nawalapitiya (Mahaweli Ganga) | 1.00 | 🟢 Normal | 0.000 |  |
| 2026-12-27 03:02:41 | Deraniyagala (Kelani Ganga) | 0.41 | 🟢 Normal | 0.000 |  |
| 2026-12-27 03:02:28 | Yaka Wewa (Ma Oya) | 0.55 | 🟢 Normal | 0.000 |  |
| 2026-12-27 03:02:14 | Peradeniya (Mahaweli Ganga) | 2.06 | 🟢 Normal | -0.021 |  |
| 2026-12-27 03:01:55 | Ellagawa (Kalu Ganga) | 5.11 | 🟢 Normal | 0.089 | 🔺 Rising |
| 2026-12-27 03:01:32 | Thanamalwila (Kirindi Oya) | 1.35 | 🟢 Normal | 0.000 |  |
| 2026-12-27 03:01:17 | Moragaswewa (Deduru Oya) | 1.19 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-27 03:01:03 | Siyambalanduwa (Heda Oya) | 1.47 | 🟢 Normal | 0.000 |  |
| 2026-12-27 03:00:34 | Wellawaya (Kirindi Oya) | 1.30 | 🟢 Normal | 0.000 |  |
| 2026-12-27 03:00:14 | Moraketiya (Walawe Ganga) | 1.70 | 🟢 Normal | 0.000 |  |
| 2026-12-27 03:00:09 | Wellawaya (Kirindi Oya) | 1.30 | 🟢 Normal | 0.000 |  |
| 2026-12-27 02:55:48 | Putupaula (Kalu Ganga) | 0.40 | 🟢 Normal | 0.290 | 🔺 Rising |

## Latest by Station

*⌛ = Latest measurement is older than **24 hours**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-27 03:04:22 | Manampitiya (Mahaweli Ganga) | 3.15 | 🟡 Alert | -0.020 |  |
| 2026-12-27 03:10:18 | Putupaula (Kalu Ganga) | 0.47 | 🟢 Normal | 0.290 | 🔺 Rising |
| 2026-12-26 18:00:11 | Weraganthota (Mahaweli Ganga) | -0.65 | 🟢 Normal | 0.193 | 🔺 Rising |
| 2026-12-27 03:01:55 | Ellagawa (Kalu Ganga) | 5.11 | 🟢 Normal | 0.089 | 🔺 Rising |
| 2026-12-27 03:07:52 | Kalawellawa (Millakanda) (Kalu Ganga) | 3.85 | 🟢 Normal | 0.042 | 🔺 Rising |
| 2026-12-27 03:05:43 | Nagalagam Street (Kelani Ganga) | 0.58 | 🟢 Normal | 0.031 | 🔺 Rising |
| 2026-12-27 03:10:07 | Glencourse (Kelani Ganga) | 9.00 | 🟢 Normal | 0.027 | 🔺 Rising |
| 2026-12-27 03:03:35 | Dunamale (Aththanagalu Oya) | 0.92 | 🟢 Normal | 0.020 | 🔺 Rising |
| 2026-12-27 03:05:52 | Hanwella (Kelani Ganga) | 0.66 | 🟢 Normal | 0.019 | 🔺 Rising |
| 2026-12-26 17:11:31 | Galgamuwa (Mee Oya) | 0.29 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-27 03:01:17 | Moragaswewa (Deduru Oya) | 1.19 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-27 03:06:13 | Kuda Oya (Kirindi Oya) | 1.44 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-27 03:03:15 | Thalgahagoda (Nilwala Ganga) | 0.78 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-27 03:03:32 | Kithulgala (Kelani Ganga) | 1.55 | 🟢 Normal | 0.000 |  |
| 2026-12-27 03:00:34 | Wellawaya (Kirindi Oya) | 1.30 | 🟢 Normal | 0.000 |  |
| 2026-12-27 03:02:43 | Nawalapitiya (Mahaweli Ganga) | 1.00 | 🟢 Normal | 0.000 |  |
| 2026-12-27 03:02:28 | Yaka Wewa (Ma Oya) | 0.55 | 🟢 Normal | 0.000 |  |
| 2026-12-27 03:05:18 | Horowpothana (Yan Oya) | 2.18 | 🟢 Normal | 0.000 |  |
| 2026-12-27 03:03:58 | Pitabeddara (Nilwala Ganga) | 1.14 | 🟢 Normal | 0.000 |  |
| 2026-12-27 03:10:35 | Norwood (Kelani Ganga) | 0.68 | 🟢 Normal | 0.000 |  |
| 2026-12-27 03:02:41 | Deraniyagala (Kelani Ganga) | 0.41 | 🟢 Normal | 0.000 |  |
| 2026-12-27 03:04:00 | Padiyathalawa (Maduru Oya) | 1.35 | 🟢 Normal | 0.000 |  |
| 2026-12-27 03:00:14 | Moraketiya (Walawe Ganga) | 1.70 | 🟢 Normal | 0.000 |  |
| 2026-12-27 03:01:03 | Siyambalanduwa (Heda Oya) | 1.47 | 🟢 Normal | 0.000 |  |
| 2026-12-27 03:05:22 | Thaldena (Mahaweli Ganga) | 0.91 | 🟢 Normal | 0.000 |  |
| 2026-12-27 03:05:36 | Katharagama (Menik Ganga) | 0.28 | 🟢 Normal | 0.000 |  |
| 2026-12-27 03:06:51 | Holombuwa (Kelani Ganga) | 0.52 | 🟢 Normal | 0.000 |  |
| 2026-12-26 18:02:14 | Thanthirimale (Malwathu Oya) | 1.18 | 🟢 Normal | 0.000 |  |
| 2026-12-27 03:17:19 | Urawa (Nilwala Ganga) | 0.77 | 🟢 Normal | 0.000 |  |
| 2026-12-27 03:01:32 | Thanamalwila (Kirindi Oya) | 1.35 | 🟢 Normal | 0.000 |  |
| 2026-12-27 03:03:02 | Giriulla (Maha Oya) | 1.21 | 🟢 Normal | -0.010 |  |
| 2026-12-27 03:05:02 | Badalgama (Maha Oya) | 2.41 | 🟢 Normal | -0.010 |  |
| 2026-12-27 03:03:00 | Nakkala (Kumbukkan Oya) | 1.53 | 🟢 Normal | -0.020 |  |
| 2026-12-27 03:02:14 | Peradeniya (Mahaweli Ganga) | 2.06 | 🟢 Normal | -0.021 |  |
| 2026-12-27 03:04:30 | Rathnapura (Kalu Ganga) | 2.05 | 🟢 Normal | -0.034 |  |
| 2026-12-27 03:11:13 | Panadugama (Nilwala Ganga) | 3.93 | 🟢 Normal | -0.039 |  |
| 2026-12-27 03:02:46 | Magura (Kalu Ganga) | 1.86 | 🟢 Normal | -0.058 |  |
| 2026-12-27 03:21:23 | Thawalama (Gin Ganga) | 1.96 | 🟢 Normal | -0.104 |  |
| 2026-12-27 03:17:36 | Baddegama (Gin Ganga) | 1.56 | 🟢 Normal | -72.000 |  |

## River Water Level Charts by Station

### Manampitiya (Mahaweli Ganga)

![Manampitiya](images/stations/manampitiya.png)

### Putupaula (Kalu Ganga)

![Putupaula](images/stations/putupaula.png)

### Weraganthota (Mahaweli Ganga)

![Weraganthota](images/stations/weraganthota.png)

### Ellagawa (Kalu Ganga)

![Ellagawa](images/stations/ellagawa.png)

### Kalawellawa (Millakanda) (Kalu Ganga)

![Kalawellawa (Millakanda)](images/stations/kalawellawa-(millakanda).png)

### Nagalagam Street (Kelani Ganga)

![Nagalagam Street](images/stations/nagalagam-street.png)

### Glencourse (Kelani Ganga)

![Glencourse](images/stations/glencourse.png)

### Dunamale (Aththanagalu Oya)

![Dunamale](images/stations/dunamale.png)

### Hanwella (Kelani Ganga)

![Hanwella](images/stations/hanwella.png)

### Galgamuwa (Mee Oya)

![Galgamuwa](images/stations/galgamuwa.png)

### Moragaswewa (Deduru Oya)

![Moragaswewa](images/stations/moragaswewa.png)

### Kuda Oya (Kirindi Oya)

![Kuda Oya](images/stations/kuda-oya.png)

### Thalgahagoda (Nilwala Ganga)

![Thalgahagoda](images/stations/thalgahagoda.png)

### Kithulgala (Kelani Ganga)

![Kithulgala](images/stations/kithulgala.png)

### Wellawaya (Kirindi Oya)

![Wellawaya](images/stations/wellawaya.png)

### Nawalapitiya (Mahaweli Ganga)

![Nawalapitiya](images/stations/nawalapitiya.png)

### Yaka Wewa (Ma Oya)

![Yaka Wewa](images/stations/yaka-wewa.png)

### Horowpothana (Yan Oya)

![Horowpothana](images/stations/horowpothana.png)

### Pitabeddara (Nilwala Ganga)

![Pitabeddara](images/stations/pitabeddara.png)

### Norwood (Kelani Ganga)

![Norwood](images/stations/norwood.png)

### Deraniyagala (Kelani Ganga)

![Deraniyagala](images/stations/deraniyagala.png)

### Padiyathalawa (Maduru Oya)

![Padiyathalawa](images/stations/padiyathalawa.png)

### Moraketiya (Walawe Ganga)

![Moraketiya](images/stations/moraketiya.png)

### Siyambalanduwa (Heda Oya)

![Siyambalanduwa](images/stations/siyambalanduwa.png)

### Thaldena (Mahaweli Ganga)

![Thaldena](images/stations/thaldena.png)

### Katharagama (Menik Ganga)

![Katharagama](images/stations/katharagama.png)

### Holombuwa (Kelani Ganga)

![Holombuwa](images/stations/holombuwa.png)

### Thanthirimale (Malwathu Oya)

![Thanthirimale](images/stations/thanthirimale.png)

### Urawa (Nilwala Ganga)

![Urawa](images/stations/urawa.png)

### Thanamalwila (Kirindi Oya)

![Thanamalwila](images/stations/thanamalwila.png)

### Giriulla (Maha Oya)

![Giriulla](images/stations/giriulla.png)

### Badalgama (Maha Oya)

![Badalgama](images/stations/badalgama.png)

### Nakkala (Kumbukkan Oya)

![Nakkala](images/stations/nakkala.png)

### Peradeniya (Mahaweli Ganga)

![Peradeniya](images/stations/peradeniya.png)

### Rathnapura (Kalu Ganga)

![Rathnapura](images/stations/rathnapura.png)

### Panadugama (Nilwala Ganga)

![Panadugama](images/stations/panadugama.png)

### Magura (Kalu Ganga)

![Magura](images/stations/magura.png)

### Thawalama (Gin Ganga)

![Thawalama](images/stations/thawalama.png)

### Baddegama (Gin Ganga)

![Baddegama](images/stations/baddegama.png)

![Maintainer](https://img.shields.io/badge/maintainer-nuuuwan-red)
![MadeWith](https://img.shields.io/badge/made_with-python-blue)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)