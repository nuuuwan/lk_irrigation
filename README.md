# lk_irrigation 🇱🇰

![Status: Live](https://img.shields.io/badge/status-live-brightgreen)
![LastUpdated](https://img.shields.io/badge/last_updated-2026--12--24_03:23:22-green)

Realtime Data about *River Water Levels* in Sri Lanka, from the [Irrigation Deptartment](https://www.irrigation.gov.lk)'s [Hydrology and Disaster Management](https://www.irrigation.gov.lk/web/index.php?option=com_content&view=article&id=27&Itemid=128&lang=en) Division.

- [Complete Dataset](data/rwlds) with **350,901 measurements** from **39** stations.
- [Scrape and load logic](src/lk_irrigation/rwld/RiverWaterLevelDataLoadMixin.py)
- [Original Data source](https://www.arcgis.com/apps/dashboards/2cffe83c9ff5497d97375498bdf3ff38)

🇱🇰 River water alerts: No active alerts.
Source: Sri Lanka Irrigation Department https://www.irrigation.gov.lk
Repo: https://github.com/nuuuwan/lk_irrigation
## River Water Level Map

![River Water Level Map](images/map.png)

## Latest measurements

*There were **33** measurements in the last **1 hour**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-24 03:23:22 | Thawalama (Gin Ganga) | 1.80 | 🟢 Normal | -0.008 |  |
| 2026-12-24 03:16:12 | Nagalagam Street (Kelani Ganga) | 0.64 | 🟢 Normal | 0.057 | 🔺 Rising |
| 2026-12-24 03:14:11 | Deraniyagala (Kelani Ganga) | 0.43 | 🟢 Normal | -1.895 |  |
| 2026-12-24 03:13:33 | Deraniyagala (Kelani Ganga) | 0.45 | 🟢 Normal | -1.895 |  |
| 2026-12-24 03:12:16 | Holombuwa (Kelani Ganga) | 0.49 | 🟢 Normal | 0.012 | 🔺 Rising |
| 2026-12-24 03:11:17 | Panadugama (Nilwala Ganga) | 4.01 | 🟢 Normal | 0.031 | 🔺 Rising |
| 2026-12-24 03:07:49 | Hanwella (Kelani Ganga) | 0.80 | 🟢 Normal | 0.069 | 🔺 Rising |
| 2026-12-24 03:07:16 | Katharagama (Menik Ganga) | 0.42 | 🟢 Normal | 0.000 |  |
| 2026-12-24 03:06:29 | Ellagawa (Kalu Ganga) | 7.68 | 🟢 Normal | 2.783 | 🔺 Rising |
| 2026-12-24 03:05:49 | Peradeniya (Mahaweli Ganga) | 2.04 | 🟢 Normal | -0.054 |  |
| 2026-12-24 03:05:39 | Baddegama (Gin Ganga) | 1.74 | 🟢 Normal | 0.000 |  |
| 2026-12-24 03:05:19 | Badalgama (Maha Oya) | 2.36 | 🟢 Normal | 0.000 |  |
| 2026-12-24 03:04:47 | Norwood (Kelani Ganga) | 0.70 | 🟢 Normal | 0.000 |  |
| 2026-12-24 03:04:37 | Siyambalanduwa (Heda Oya) | 0.78 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-24 03:04:19 | Nawalapitiya (Mahaweli Ganga) | 1.01 | 🟢 Normal | 0.000 |  |
| 2026-12-24 03:03:53 | Nawalapitiya (Mahaweli Ganga) | 1.01 | 🟢 Normal | 0.000 |  |
| 2026-12-24 03:03:40 | Rathnapura (Kalu Ganga) | 1.35 | 🟢 Normal | -0.010 |  |
| 2026-12-24 03:03:34 | Glencourse (Kelani Ganga) | 9.29 | 🟢 Normal | -0.010 |  |
| 2026-12-24 03:03:28 | Nakkala (Kumbukkan Oya) | 1.03 | 🟢 Normal | 0.000 |  |
| 2026-12-24 03:03:20 | Magura (Kalu Ganga) | 3.45 | 🟢 Normal | -0.052 |  |
| 2026-12-24 03:02:51 | Kithulgala (Kelani Ganga) | 1.56 | 🟢 Normal | 0.000 |  |
| 2026-12-24 03:02:43 | Thanamalwila (Kirindi Oya) | 1.29 | 🟢 Normal | 0.000 |  |
| 2026-12-24 03:02:38 | Manampitiya (Mahaweli Ganga) | 1.33 | 🟢 Normal | -0.055 |  |
| 2026-12-24 03:02:37 | Dunamale (Aththanagalu Oya) | 0.99 | 🟢 Normal | -0.010 |  |
| 2026-12-24 03:02:29 | Moragaswewa (Deduru Oya) | 0.58 | 🟢 Normal | -0.010 |  |
| 2026-12-24 03:02:21 | Giriulla (Maha Oya) | 1.20 | 🟢 Normal | 0.000 |  |
| 2026-12-24 03:02:05 | Pitabeddara (Nilwala Ganga) | 1.60 | 🟢 Normal | 0.000 |  |
| 2026-12-24 03:01:48 | Thaldena (Mahaweli Ganga) | 0.67 | 🟢 Normal | 0.000 |  |
| 2026-12-24 03:01:48 | Kalawellawa (Millakanda) (Kalu Ganga) | 2.30 | 🟢 Normal | 0.000 |  |
| 2026-12-24 03:01:40 | Padiyathalawa (Maduru Oya) | 0.90 | 🟢 Normal | 0.020 | 🔺 Rising |
| 2026-12-24 03:01:01 | Horowpothana (Yan Oya) | 2.11 | 🟢 Normal | -0.006 |  |
| 2026-12-24 03:00:30 | Moraketiya (Walawe Ganga) | 1.05 | 🟢 Normal | 0.000 |  |
| 2026-12-24 03:00:19 | Wellawaya (Kirindi Oya) | 1.32 | 🟢 Normal | 0.000 |  |

## Latest by Station

*⌛ = Latest measurement is older than **24 hours**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-24 03:06:29 | Ellagawa (Kalu Ganga) | 7.68 | 🟢 Normal | 2.783 | 🔺 Rising |
| 2026-12-24 03:07:49 | Hanwella (Kelani Ganga) | 0.80 | 🟢 Normal | 0.069 | 🔺 Rising |
| 2026-12-24 00:07:40 | Putupaula (Kalu Ganga) | 0.45 | 🟢 Normal | 0.067 | 🔺 Rising |
| 2026-12-24 03:16:12 | Nagalagam Street (Kelani Ganga) | 0.64 | 🟢 Normal | 0.057 | 🔺 Rising |
| 2026-12-24 03:11:17 | Panadugama (Nilwala Ganga) | 4.01 | 🟢 Normal | 0.031 | 🔺 Rising |
| 2026-12-24 02:01:18 | Thalgahagoda (Nilwala Ganga) | 0.65 | 🟢 Normal | 0.021 | 🔺 Rising |
| 2026-12-24 03:01:40 | Padiyathalawa (Maduru Oya) | 0.90 | 🟢 Normal | 0.020 | 🔺 Rising |
| 2026-12-24 03:12:16 | Holombuwa (Kelani Ganga) | 0.49 | 🟢 Normal | 0.012 | 🔺 Rising |
| 2026-12-24 03:04:37 | Siyambalanduwa (Heda Oya) | 0.78 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-24 02:01:11 | Kuda Oya (Kirindi Oya) | 1.41 | 🟢 Normal | 0.005 | 🔺 Rising |
| 2026-12-24 03:02:51 | Kithulgala (Kelani Ganga) | 1.56 | 🟢 Normal | 0.000 |  |
| 2026-12-23 18:04:10 | Weraganthota (Mahaweli Ganga) | -1.70 | 🟢 Normal | 0.000 |  |
| 2026-12-24 03:00:19 | Wellawaya (Kirindi Oya) | 1.32 | 🟢 Normal | 0.000 |  |
| 2026-12-24 03:03:28 | Nakkala (Kumbukkan Oya) | 1.03 | 🟢 Normal | 0.000 |  |
| 2026-12-24 03:04:19 | Nawalapitiya (Mahaweli Ganga) | 1.01 | 🟢 Normal | 0.000 |  |
| 2026-12-24 02:01:39 | Yaka Wewa (Ma Oya) | 0.55 | 🟢 Normal | 0.000 |  |
| 2026-12-24 03:02:21 | Giriulla (Maha Oya) | 1.20 | 🟢 Normal | 0.000 |  |
| 2026-12-23 18:03:13 | Galgamuwa (Mee Oya) | 0.35 | 🟢 Normal | 0.000 |  |
| 2026-12-24 03:02:05 | Pitabeddara (Nilwala Ganga) | 1.60 | 🟢 Normal | 0.000 |  |
| 2026-12-24 03:04:47 | Norwood (Kelani Ganga) | 0.70 | 🟢 Normal | 0.000 |  |
| 2026-12-24 03:05:39 | Baddegama (Gin Ganga) | 1.74 | 🟢 Normal | 0.000 |  |
| 2026-12-24 03:00:30 | Moraketiya (Walawe Ganga) | 1.05 | 🟢 Normal | 0.000 |  |
| 2026-12-24 03:01:48 | Thaldena (Mahaweli Ganga) | 0.67 | 🟢 Normal | 0.000 |  |
| 2026-12-24 03:07:16 | Katharagama (Menik Ganga) | 0.42 | 🟢 Normal | 0.000 |  |
| 2026-12-24 03:05:19 | Badalgama (Maha Oya) | 2.36 | 🟢 Normal | 0.000 |  |
| 2026-12-24 03:02:43 | Thanamalwila (Kirindi Oya) | 1.29 | 🟢 Normal | 0.000 |  |
| 2026-12-24 03:01:48 | Kalawellawa (Millakanda) (Kalu Ganga) | 2.30 | 🟢 Normal | 0.000 |  |
| 2026-12-24 03:01:01 | Horowpothana (Yan Oya) | 2.11 | 🟢 Normal | -0.006 |  |
| 2026-12-24 03:23:22 | Thawalama (Gin Ganga) | 1.80 | 🟢 Normal | -0.008 |  |
| 2026-12-24 03:03:34 | Glencourse (Kelani Ganga) | 9.29 | 🟢 Normal | -0.010 |  |
| 2026-12-24 03:03:40 | Rathnapura (Kalu Ganga) | 1.35 | 🟢 Normal | -0.010 |  |
| 2026-12-24 03:02:29 | Moragaswewa (Deduru Oya) | 0.58 | 🟢 Normal | -0.010 |  |
| 2026-12-24 03:02:37 | Dunamale (Aththanagalu Oya) | 0.99 | 🟢 Normal | -0.010 |  |
| 2026-12-24 02:04:42 | Urawa (Nilwala Ganga) | 0.90 | 🟢 Normal | -0.012 |  |
| 2026-12-23 18:03:18 | Thanthirimale (Malwathu Oya) | 1.30 | 🟢 Normal | -0.020 |  |
| 2026-12-24 03:03:20 | Magura (Kalu Ganga) | 3.45 | 🟢 Normal | -0.052 |  |
| 2026-12-24 03:05:49 | Peradeniya (Mahaweli Ganga) | 2.04 | 🟢 Normal | -0.054 |  |
| 2026-12-24 03:02:38 | Manampitiya (Mahaweli Ganga) | 1.33 | 🟢 Normal | -0.055 |  |
| 2026-12-24 03:14:11 | Deraniyagala (Kelani Ganga) | 0.43 | 🟢 Normal | -1.895 |  |

## River Water Level Charts by Station

### Ellagawa (Kalu Ganga)

![Ellagawa](images/stations/ellagawa.png)

### Hanwella (Kelani Ganga)

![Hanwella](images/stations/hanwella.png)

### Putupaula (Kalu Ganga)

![Putupaula](images/stations/putupaula.png)

### Nagalagam Street (Kelani Ganga)

![Nagalagam Street](images/stations/nagalagam-street.png)

### Panadugama (Nilwala Ganga)

![Panadugama](images/stations/panadugama.png)

### Thalgahagoda (Nilwala Ganga)

![Thalgahagoda](images/stations/thalgahagoda.png)

### Padiyathalawa (Maduru Oya)

![Padiyathalawa](images/stations/padiyathalawa.png)

### Holombuwa (Kelani Ganga)

![Holombuwa](images/stations/holombuwa.png)

### Siyambalanduwa (Heda Oya)

![Siyambalanduwa](images/stations/siyambalanduwa.png)

### Kuda Oya (Kirindi Oya)

![Kuda Oya](images/stations/kuda-oya.png)

### Kithulgala (Kelani Ganga)

![Kithulgala](images/stations/kithulgala.png)

### Weraganthota (Mahaweli Ganga)

![Weraganthota](images/stations/weraganthota.png)

### Wellawaya (Kirindi Oya)

![Wellawaya](images/stations/wellawaya.png)

### Nakkala (Kumbukkan Oya)

![Nakkala](images/stations/nakkala.png)

### Nawalapitiya (Mahaweli Ganga)

![Nawalapitiya](images/stations/nawalapitiya.png)

### Yaka Wewa (Ma Oya)

![Yaka Wewa](images/stations/yaka-wewa.png)

### Giriulla (Maha Oya)

![Giriulla](images/stations/giriulla.png)

### Galgamuwa (Mee Oya)

![Galgamuwa](images/stations/galgamuwa.png)

### Pitabeddara (Nilwala Ganga)

![Pitabeddara](images/stations/pitabeddara.png)

### Norwood (Kelani Ganga)

![Norwood](images/stations/norwood.png)

### Baddegama (Gin Ganga)

![Baddegama](images/stations/baddegama.png)

### Moraketiya (Walawe Ganga)

![Moraketiya](images/stations/moraketiya.png)

### Thaldena (Mahaweli Ganga)

![Thaldena](images/stations/thaldena.png)

### Katharagama (Menik Ganga)

![Katharagama](images/stations/katharagama.png)

### Badalgama (Maha Oya)

![Badalgama](images/stations/badalgama.png)

### Thanamalwila (Kirindi Oya)

![Thanamalwila](images/stations/thanamalwila.png)

### Kalawellawa (Millakanda) (Kalu Ganga)

![Kalawellawa (Millakanda)](images/stations/kalawellawa-(millakanda).png)

### Horowpothana (Yan Oya)

![Horowpothana](images/stations/horowpothana.png)

### Thawalama (Gin Ganga)

![Thawalama](images/stations/thawalama.png)

### Glencourse (Kelani Ganga)

![Glencourse](images/stations/glencourse.png)

### Rathnapura (Kalu Ganga)

![Rathnapura](images/stations/rathnapura.png)

### Moragaswewa (Deduru Oya)

![Moragaswewa](images/stations/moragaswewa.png)

### Dunamale (Aththanagalu Oya)

![Dunamale](images/stations/dunamale.png)

### Urawa (Nilwala Ganga)

![Urawa](images/stations/urawa.png)

### Thanthirimale (Malwathu Oya)

![Thanthirimale](images/stations/thanthirimale.png)

### Magura (Kalu Ganga)

![Magura](images/stations/magura.png)

### Peradeniya (Mahaweli Ganga)

![Peradeniya](images/stations/peradeniya.png)

### Manampitiya (Mahaweli Ganga)

![Manampitiya](images/stations/manampitiya.png)

### Deraniyagala (Kelani Ganga)

![Deraniyagala](images/stations/deraniyagala.png)

![Maintainer](https://img.shields.io/badge/maintainer-nuuuwan-red)
![MadeWith](https://img.shields.io/badge/made_with-python-blue)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)