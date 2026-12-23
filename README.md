# lk_irrigation 🇱🇰

![Status: Live](https://img.shields.io/badge/status-live-brightgreen)
![LastUpdated](https://img.shields.io/badge/last_updated-2026--12--24_04:28:08-green)

Realtime Data about *River Water Levels* in Sri Lanka, from the [Irrigation Deptartment](https://www.irrigation.gov.lk)'s [Hydrology and Disaster Management](https://www.irrigation.gov.lk/web/index.php?option=com_content&view=article&id=27&Itemid=128&lang=en) Division.

- [Complete Dataset](data/rwlds) with **350,937 measurements** from **39** stations.
- [Scrape and load logic](src/lk_irrigation/rwld/RiverWaterLevelDataLoadMixin.py)
- [Original Data source](https://www.arcgis.com/apps/dashboards/2cffe83c9ff5497d97375498bdf3ff38)

🇱🇰 River water alerts: No active alerts.
Source: Sri Lanka Irrigation Department https://www.irrigation.gov.lk
Repo: https://github.com/nuuuwan/lk_irrigation
## River Water Level Map

![River Water Level Map](images/map.png)

## Latest measurements

*There were **34** measurements in the last **1 hour**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-24 04:28:08 | Deraniyagala (Kelani Ganga) | 0.43 | 🟢 Normal | 0.000 |  |
| 2026-12-24 04:24:32 | Thaldena (Mahaweli Ganga) | 0.69 | 🟢 Normal | 0.015 | 🔺 Rising |
| 2026-12-24 04:21:32 | Pitabeddara (Nilwala Ganga) | 1.60 | 🟢 Normal | 0.000 |  |
| 2026-12-24 04:21:05 | Moraketiya (Walawe Ganga) | 1.05 | 🟢 Normal | 0.000 |  |
| 2026-12-24 04:10:16 | Baddegama (Gin Ganga) | 1.74 | 🟢 Normal | 0.000 |  |
| 2026-12-24 04:08:17 | Siyambalanduwa (Heda Oya) | 0.82 | 🟢 Normal | 0.038 | 🔺 Rising |
| 2026-12-24 04:08:05 | Norwood (Kelani Ganga) | 0.71 | 🟢 Normal | 0.009 | 🔺 Rising |
| 2026-12-24 04:07:45 | Badalgama (Maha Oya) | 2.35 | 🟢 Normal | -0.010 |  |
| 2026-12-24 04:07:16 | Thalgahagoda (Nilwala Ganga) | 0.70 | 🟢 Normal | 0.000 |  |
| 2026-12-24 04:07:13 | Thawalama (Gin Ganga) | 1.84 | 🟢 Normal | 0.000 |  |
| 2026-12-24 04:07:11 | Thawalama (Gin Ganga) | 1.84 | 🟢 Normal | 0.000 |  |
| 2026-12-24 04:06:30 | Katharagama (Menik Ganga) | 0.42 | 🟢 Normal | 0.000 |  |
| 2026-12-24 04:06:04 | Moragaswewa (Deduru Oya) | 0.57 | 🟢 Normal | -0.009 |  |
| 2026-12-24 04:05:48 | Putupaula (Kalu Ganga) | 0.36 | 🟢 Normal | -0.023 |  |
| 2026-12-24 04:05:09 | Nagalagam Street (Kelani Ganga) | 0.55 | 🟢 Normal | -0.112 |  |
| 2026-12-24 04:04:58 | Thanamalwila (Kirindi Oya) | 1.29 | 🟢 Normal | 0.000 |  |
| 2026-12-24 04:04:56 | Hanwella (Kelani Ganga) | 0.87 | 🟢 Normal | 0.074 | 🔺 Rising |
| 2026-12-24 04:02:56 | Glencourse (Kelani Ganga) | 9.22 | 🟢 Normal | -0.071 |  |
| 2026-12-24 04:02:53 | Horowpothana (Yan Oya) | 2.11 | 🟢 Normal | 0.000 |  |
| 2026-12-24 04:02:37 | Holombuwa (Kelani Ganga) | 0.48 | 🟢 Normal | -0.012 |  |
| 2026-12-24 04:02:29 | Peradeniya (Mahaweli Ganga) | 2.00 | 🟢 Normal | -0.042 |  |
| 2026-12-24 04:02:26 | Dunamale (Aththanagalu Oya) | 0.98 | 🟢 Normal | -0.010 |  |
| 2026-12-24 04:02:12 | Kithulgala (Kelani Ganga) | 1.57 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-24 04:02:11 | Padiyathalawa (Maduru Oya) | 0.90 | 🟢 Normal | 0.000 |  |
| 2026-12-24 04:02:11 | Yaka Wewa (Ma Oya) | 0.55 | 🟢 Normal | 0.000 |  |
| 2026-12-24 04:02:05 | Nakkala (Kumbukkan Oya) | 1.03 | 🟢 Normal | 0.000 |  |
| 2026-12-24 04:01:51 | Giriulla (Maha Oya) | 1.00 | 🟢 Normal | -0.202 |  |
| 2026-12-24 04:01:46 | Yaka Wewa (Ma Oya) | 0.55 | 🟢 Normal | 0.000 |  |
| 2026-12-24 04:01:38 | Nawalapitiya (Mahaweli Ganga) | 1.01 | 🟢 Normal | 0.000 |  |
| 2026-12-24 04:01:26 | Kalawellawa (Millakanda) (Kalu Ganga) | 2.27 | 🟢 Normal | -0.030 |  |
| 2026-12-24 04:01:16 | Ellagawa (Kalu Ganga) | 4.69 | 🟢 Normal | -3.275 |  |
| 2026-12-24 04:01:13 | Kuda Oya (Kirindi Oya) | 1.41 | 🟢 Normal | 0.000 |  |
| 2026-12-24 04:01:09 | Manampitiya (Mahaweli Ganga) | 1.31 | 🟢 Normal | -0.021 |  |
| 2026-12-24 04:00:29 | Wellawaya (Kirindi Oya) | 1.32 | 🟢 Normal | 0.000 |  |

## Latest by Station

*⌛ = Latest measurement is older than **24 hours**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-24 04:04:56 | Hanwella (Kelani Ganga) | 0.87 | 🟢 Normal | 0.074 | 🔺 Rising |
| 2026-12-24 04:08:17 | Siyambalanduwa (Heda Oya) | 0.82 | 🟢 Normal | 0.038 | 🔺 Rising |
| 2026-12-24 03:11:17 | Panadugama (Nilwala Ganga) | 4.01 | 🟢 Normal | 0.031 | 🔺 Rising |
| 2026-12-24 04:24:32 | Thaldena (Mahaweli Ganga) | 0.69 | 🟢 Normal | 0.015 | 🔺 Rising |
| 2026-12-24 04:02:12 | Kithulgala (Kelani Ganga) | 1.57 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-24 04:08:05 | Norwood (Kelani Ganga) | 0.71 | 🟢 Normal | 0.009 | 🔺 Rising |
| 2026-12-23 18:04:10 | Weraganthota (Mahaweli Ganga) | -1.70 | 🟢 Normal | 0.000 |  |
| 2026-12-24 04:00:29 | Wellawaya (Kirindi Oya) | 1.32 | 🟢 Normal | 0.000 |  |
| 2026-12-24 04:02:05 | Nakkala (Kumbukkan Oya) | 1.03 | 🟢 Normal | 0.000 |  |
| 2026-12-24 04:01:38 | Nawalapitiya (Mahaweli Ganga) | 1.01 | 🟢 Normal | 0.000 |  |
| 2026-12-24 04:02:11 | Yaka Wewa (Ma Oya) | 0.55 | 🟢 Normal | 0.000 |  |
| 2026-12-24 04:02:53 | Horowpothana (Yan Oya) | 2.11 | 🟢 Normal | 0.000 |  |
| 2026-12-23 18:03:13 | Galgamuwa (Mee Oya) | 0.35 | 🟢 Normal | 0.000 |  |
| 2026-12-24 04:21:32 | Pitabeddara (Nilwala Ganga) | 1.60 | 🟢 Normal | 0.000 |  |
| 2026-12-24 04:28:08 | Deraniyagala (Kelani Ganga) | 0.43 | 🟢 Normal | 0.000 |  |
| 2026-12-24 04:10:16 | Baddegama (Gin Ganga) | 1.74 | 🟢 Normal | 0.000 |  |
| 2026-12-24 04:02:11 | Padiyathalawa (Maduru Oya) | 0.90 | 🟢 Normal | 0.000 |  |
| 2026-12-24 04:21:05 | Moraketiya (Walawe Ganga) | 1.05 | 🟢 Normal | 0.000 |  |
| 2026-12-24 04:06:30 | Katharagama (Menik Ganga) | 0.42 | 🟢 Normal | 0.000 |  |
| 2026-12-24 04:07:13 | Thawalama (Gin Ganga) | 1.84 | 🟢 Normal | 0.000 |  |
| 2026-12-24 03:41:11 | Urawa (Nilwala Ganga) | 0.90 | 🟢 Normal | 0.000 |  |
| 2026-12-24 04:07:16 | Thalgahagoda (Nilwala Ganga) | 0.70 | 🟢 Normal | 0.000 |  |
| 2026-12-24 04:01:13 | Kuda Oya (Kirindi Oya) | 1.41 | 🟢 Normal | 0.000 |  |
| 2026-12-24 04:04:58 | Thanamalwila (Kirindi Oya) | 1.29 | 🟢 Normal | 0.000 |  |
| 2026-12-24 04:06:04 | Moragaswewa (Deduru Oya) | 0.57 | 🟢 Normal | -0.009 |  |
| 2026-12-24 04:07:45 | Badalgama (Maha Oya) | 2.35 | 🟢 Normal | -0.010 |  |
| 2026-12-24 03:03:40 | Rathnapura (Kalu Ganga) | 1.35 | 🟢 Normal | -0.010 |  |
| 2026-12-24 04:02:26 | Dunamale (Aththanagalu Oya) | 0.98 | 🟢 Normal | -0.010 |  |
| 2026-12-24 04:02:37 | Holombuwa (Kelani Ganga) | 0.48 | 🟢 Normal | -0.012 |  |
| 2026-12-23 18:03:18 | Thanthirimale (Malwathu Oya) | 1.30 | 🟢 Normal | -0.020 |  |
| 2026-12-24 04:01:09 | Manampitiya (Mahaweli Ganga) | 1.31 | 🟢 Normal | -0.021 |  |
| 2026-12-24 04:05:48 | Putupaula (Kalu Ganga) | 0.36 | 🟢 Normal | -0.023 |  |
| 2026-12-24 04:01:26 | Kalawellawa (Millakanda) (Kalu Ganga) | 2.27 | 🟢 Normal | -0.030 |  |
| 2026-12-24 04:02:29 | Peradeniya (Mahaweli Ganga) | 2.00 | 🟢 Normal | -0.042 |  |
| 2026-12-24 03:03:20 | Magura (Kalu Ganga) | 3.45 | 🟢 Normal | -0.052 |  |
| 2026-12-24 04:02:56 | Glencourse (Kelani Ganga) | 9.22 | 🟢 Normal | -0.071 |  |
| 2026-12-24 04:05:09 | Nagalagam Street (Kelani Ganga) | 0.55 | 🟢 Normal | -0.112 |  |
| 2026-12-24 04:01:51 | Giriulla (Maha Oya) | 1.00 | 🟢 Normal | -0.202 |  |
| 2026-12-24 04:01:16 | Ellagawa (Kalu Ganga) | 4.69 | 🟢 Normal | -3.275 |  |

## River Water Level Charts by Station

### Hanwella (Kelani Ganga)

![Hanwella](images/stations/hanwella.png)

### Siyambalanduwa (Heda Oya)

![Siyambalanduwa](images/stations/siyambalanduwa.png)

### Panadugama (Nilwala Ganga)

![Panadugama](images/stations/panadugama.png)

### Thaldena (Mahaweli Ganga)

![Thaldena](images/stations/thaldena.png)

### Kithulgala (Kelani Ganga)

![Kithulgala](images/stations/kithulgala.png)

### Norwood (Kelani Ganga)

![Norwood](images/stations/norwood.png)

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

### Horowpothana (Yan Oya)

![Horowpothana](images/stations/horowpothana.png)

### Galgamuwa (Mee Oya)

![Galgamuwa](images/stations/galgamuwa.png)

### Pitabeddara (Nilwala Ganga)

![Pitabeddara](images/stations/pitabeddara.png)

### Deraniyagala (Kelani Ganga)

![Deraniyagala](images/stations/deraniyagala.png)

### Baddegama (Gin Ganga)

![Baddegama](images/stations/baddegama.png)

### Padiyathalawa (Maduru Oya)

![Padiyathalawa](images/stations/padiyathalawa.png)

### Moraketiya (Walawe Ganga)

![Moraketiya](images/stations/moraketiya.png)

### Katharagama (Menik Ganga)

![Katharagama](images/stations/katharagama.png)

### Thawalama (Gin Ganga)

![Thawalama](images/stations/thawalama.png)

### Urawa (Nilwala Ganga)

![Urawa](images/stations/urawa.png)

### Thalgahagoda (Nilwala Ganga)

![Thalgahagoda](images/stations/thalgahagoda.png)

### Kuda Oya (Kirindi Oya)

![Kuda Oya](images/stations/kuda-oya.png)

### Thanamalwila (Kirindi Oya)

![Thanamalwila](images/stations/thanamalwila.png)

### Moragaswewa (Deduru Oya)

![Moragaswewa](images/stations/moragaswewa.png)

### Badalgama (Maha Oya)

![Badalgama](images/stations/badalgama.png)

### Rathnapura (Kalu Ganga)

![Rathnapura](images/stations/rathnapura.png)

### Dunamale (Aththanagalu Oya)

![Dunamale](images/stations/dunamale.png)

### Holombuwa (Kelani Ganga)

![Holombuwa](images/stations/holombuwa.png)

### Thanthirimale (Malwathu Oya)

![Thanthirimale](images/stations/thanthirimale.png)

### Manampitiya (Mahaweli Ganga)

![Manampitiya](images/stations/manampitiya.png)

### Putupaula (Kalu Ganga)

![Putupaula](images/stations/putupaula.png)

### Kalawellawa (Millakanda) (Kalu Ganga)

![Kalawellawa (Millakanda)](images/stations/kalawellawa-(millakanda).png)

### Peradeniya (Mahaweli Ganga)

![Peradeniya](images/stations/peradeniya.png)

### Magura (Kalu Ganga)

![Magura](images/stations/magura.png)

### Glencourse (Kelani Ganga)

![Glencourse](images/stations/glencourse.png)

### Nagalagam Street (Kelani Ganga)

![Nagalagam Street](images/stations/nagalagam-street.png)

### Giriulla (Maha Oya)

![Giriulla](images/stations/giriulla.png)

### Ellagawa (Kalu Ganga)

![Ellagawa](images/stations/ellagawa.png)

![Maintainer](https://img.shields.io/badge/maintainer-nuuuwan-red)
![MadeWith](https://img.shields.io/badge/made_with-python-blue)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)