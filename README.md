# lk_irrigation 🇱🇰

![Status: Live](https://img.shields.io/badge/status-live-brightgreen)
![LastUpdated](https://img.shields.io/badge/last_updated-2026--12--27_23:21:48-green)

Realtime Data about *River Water Levels* in Sri Lanka, from the [Irrigation Deptartment](https://www.irrigation.gov.lk)'s [Hydrology and Disaster Management](https://www.irrigation.gov.lk/web/index.php?option=com_content&view=article&id=27&Itemid=128&lang=en) Division.

- [Complete Dataset](data/rwlds) with **354,354 measurements** from **39** stations.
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
| 2026-12-27 23:21:48 | Pitabeddara (Nilwala Ganga) | 1.13 | 🟢 Normal | 0.000 |  |
| 2026-12-27 23:15:57 | Giriulla (Maha Oya) | 1.17 | 🟢 Normal | 0.000 |  |
| 2026-12-27 23:15:07 | Ellagawa (Kalu Ganga) | 5.42 | 🟢 Normal | 0.155 | 🔺 Rising |
| 2026-12-27 23:12:07 | Norwood (Kelani Ganga) | 0.85 | 🟢 Normal | -0.009 |  |
| 2026-12-27 23:11:34 | Baddegama (Gin Ganga) | 1.36 | 🟢 Normal | 0.059 | 🔺 Rising |
| 2026-12-27 23:10:00 | Magura (Kalu Ganga) | 2.95 | 🟢 Normal | 0.189 | 🔺 Rising |
| 2026-12-27 23:09:57 | Katharagama (Menik Ganga) | 0.21 | 🟢 Normal | 0.000 |  |
| 2026-12-27 23:09:24 | Horowpothana (Yan Oya) | 2.15 | 🟢 Normal | 0.000 |  |
| 2026-12-27 23:08:26 | Katharagama (Menik Ganga) | 0.21 | 🟢 Normal | 0.000 |  |
| 2026-12-27 23:07:14 | Kalawellawa (Millakanda) (Kalu Ganga) | 2.94 | 🟢 Normal | 0.114 | 🔺 Rising |
| 2026-12-27 23:06:38 | Thawalama (Gin Ganga) | 2.48 | 🟢 Normal | -0.080 |  |
| 2026-12-27 23:06:18 | Holombuwa (Kelani Ganga) | 0.46 | 🟢 Normal | 0.000 |  |
| 2026-12-27 23:06:16 | Hanwella (Kelani Ganga) | 0.72 | 🟢 Normal | -0.048 |  |
| 2026-12-27 23:05:11 | Glencourse (Kelani Ganga) | 8.86 | 🟢 Normal | 0.000 |  |
| 2026-12-27 23:04:46 | Thanamalwila (Kirindi Oya) | 1.31 | 🟢 Normal | -0.010 |  |
| 2026-12-27 23:04:45 | Padiyathalawa (Maduru Oya) | 1.18 | 🟢 Normal | -0.020 |  |
| 2026-12-27 23:04:42 | Thaldena (Mahaweli Ganga) | 0.81 | 🟢 Normal | -0.013 |  |
| 2026-12-27 23:04:38 | Siyambalanduwa (Heda Oya) | 1.19 | 🟢 Normal | 0.000 |  |
| 2026-12-27 23:04:30 | Thalgahagoda (Nilwala Ganga) | 0.58 | 🟢 Normal | -0.038 |  |
| 2026-12-27 23:04:21 | Manampitiya (Mahaweli Ganga) | 2.11 | 🟢 Normal | -0.050 |  |
| 2026-12-27 23:04:21 | Dunamale (Aththanagalu Oya) | 1.08 | 🟢 Normal | -0.011 |  |
| 2026-12-27 23:02:54 | Rathnapura (Kalu Ganga) | 3.46 | 🟢 Normal | 0.080 | 🔺 Rising |
| 2026-12-27 23:02:51 | Panadugama (Nilwala Ganga) | 3.16 | 🟢 Normal | -0.031 |  |
| 2026-12-27 23:02:43 | Badalgama (Maha Oya) | 2.33 | 🟢 Normal | 0.000 |  |
| 2026-12-27 23:02:40 | Kithulgala (Kelani Ganga) | 1.68 | 🟢 Normal | -0.022 |  |
| 2026-12-27 23:02:01 | Moraketiya (Walawe Ganga) | 1.02 | 🟢 Normal | 0.000 |  |
| 2026-12-27 23:02:01 | Yaka Wewa (Ma Oya) | 0.55 | 🟢 Normal | 0.000 |  |
| 2026-12-27 23:01:59 | Nagalagam Street (Kelani Ganga) | 0.30 | 🟢 Normal | 0.000 |  |
| 2026-12-27 23:01:41 | Kuda Oya (Kirindi Oya) | 1.40 | 🟢 Normal | 0.000 |  |
| 2026-12-27 23:01:39 | Kuda Oya (Kirindi Oya) | 1.40 | 🟢 Normal | 0.000 |  |
| 2026-12-27 23:01:05 | Nakkala (Kumbukkan Oya) | 1.33 | 🟢 Normal | 0.000 |  |
| 2026-12-27 23:01:05 | Wellawaya (Kirindi Oya) | 1.28 | 🟢 Normal | 0.000 |  |
| 2026-12-27 23:00:22 | Peradeniya (Mahaweli Ganga) | 2.18 | 🟢 Normal | -0.031 |  |

## Latest by Station

*⌛ = Latest measurement is older than **24 hours**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-27 23:10:00 | Magura (Kalu Ganga) | 2.95 | 🟢 Normal | 0.189 | 🔺 Rising |
| 2026-12-27 23:15:07 | Ellagawa (Kalu Ganga) | 5.42 | 🟢 Normal | 0.155 | 🔺 Rising |
| 2026-12-27 23:07:14 | Kalawellawa (Millakanda) (Kalu Ganga) | 2.94 | 🟢 Normal | 0.114 | 🔺 Rising |
| 2026-12-27 23:02:54 | Rathnapura (Kalu Ganga) | 3.46 | 🟢 Normal | 0.080 | 🔺 Rising |
| 2026-12-27 23:11:34 | Baddegama (Gin Ganga) | 1.36 | 🟢 Normal | 0.059 | 🔺 Rising |
| 2026-12-27 22:04:48 | Deraniyagala (Kelani Ganga) | 1.47 | 🟢 Normal | 0.051 | 🔺 Rising |
| 2026-12-27 18:00:31 | Thanthirimale (Malwathu Oya) | 1.31 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-27 18:02:35 | Weraganthota (Mahaweli Ganga) | -1.18 | 🟢 Normal | 0.000 |  |
| 2026-12-27 23:01:05 | Wellawaya (Kirindi Oya) | 1.28 | 🟢 Normal | 0.000 |  |
| 2026-12-27 23:01:05 | Nakkala (Kumbukkan Oya) | 1.33 | 🟢 Normal | 0.000 |  |
| 2026-12-27 22:01:28 | Moragaswewa (Deduru Oya) | 1.08 | 🟢 Normal | 0.000 |  |
| 2026-12-27 22:04:06 | Nawalapitiya (Mahaweli Ganga) | 1.02 | 🟢 Normal | 0.000 |  |
| 2026-12-27 23:02:01 | Yaka Wewa (Ma Oya) | 0.55 | 🟢 Normal | 0.000 |  |
| 2026-12-27 23:15:57 | Giriulla (Maha Oya) | 1.17 | 🟢 Normal | 0.000 |  |
| 2026-12-27 23:09:24 | Horowpothana (Yan Oya) | 2.15 | 🟢 Normal | 0.000 |  |
| 2026-12-27 18:01:45 | Galgamuwa (Mee Oya) | 0.23 | 🟢 Normal | 0.000 |  |
| 2026-12-27 23:21:48 | Pitabeddara (Nilwala Ganga) | 1.13 | 🟢 Normal | 0.000 |  |
| 2026-12-27 23:01:59 | Nagalagam Street (Kelani Ganga) | 0.30 | 🟢 Normal | 0.000 |  |
| 2026-12-27 23:05:11 | Glencourse (Kelani Ganga) | 8.86 | 🟢 Normal | 0.000 |  |
| 2026-12-27 23:02:01 | Moraketiya (Walawe Ganga) | 1.02 | 🟢 Normal | 0.000 |  |
| 2026-12-27 23:04:38 | Siyambalanduwa (Heda Oya) | 1.19 | 🟢 Normal | 0.000 |  |
| 2026-12-27 23:09:57 | Katharagama (Menik Ganga) | 0.21 | 🟢 Normal | 0.000 |  |
| 2026-12-27 23:02:43 | Badalgama (Maha Oya) | 2.33 | 🟢 Normal | 0.000 |  |
| 2026-12-27 23:06:18 | Holombuwa (Kelani Ganga) | 0.46 | 🟢 Normal | 0.000 |  |
| 2026-12-27 23:01:41 | Kuda Oya (Kirindi Oya) | 1.40 | 🟢 Normal | 0.000 |  |
| 2026-12-27 23:12:07 | Norwood (Kelani Ganga) | 0.85 | 🟢 Normal | -0.009 |  |
| 2026-12-27 23:04:46 | Thanamalwila (Kirindi Oya) | 1.31 | 🟢 Normal | -0.010 |  |
| 2026-12-27 22:06:55 | Urawa (Nilwala Ganga) | 0.73 | 🟢 Normal | -0.011 |  |
| 2026-12-27 23:04:21 | Dunamale (Aththanagalu Oya) | 1.08 | 🟢 Normal | -0.011 |  |
| 2026-12-27 23:04:42 | Thaldena (Mahaweli Ganga) | 0.81 | 🟢 Normal | -0.013 |  |
| 2026-12-27 23:04:45 | Padiyathalawa (Maduru Oya) | 1.18 | 🟢 Normal | -0.020 |  |
| 2026-12-27 23:02:40 | Kithulgala (Kelani Ganga) | 1.68 | 🟢 Normal | -0.022 |  |
| 2026-12-27 23:02:51 | Panadugama (Nilwala Ganga) | 3.16 | 🟢 Normal | -0.031 |  |
| 2026-12-27 23:00:22 | Peradeniya (Mahaweli Ganga) | 2.18 | 🟢 Normal | -0.031 |  |
| 2026-12-27 23:04:30 | Thalgahagoda (Nilwala Ganga) | 0.58 | 🟢 Normal | -0.038 |  |
| 2026-12-27 23:06:16 | Hanwella (Kelani Ganga) | 0.72 | 🟢 Normal | -0.048 |  |
| 2026-12-27 23:04:21 | Manampitiya (Mahaweli Ganga) | 2.11 | 🟢 Normal | -0.050 |  |
| 2026-12-27 23:06:38 | Thawalama (Gin Ganga) | 2.48 | 🟢 Normal | -0.080 |  |
| 2026-12-27 22:05:44 | Putupaula (Kalu Ganga) | 0.43 | 🟢 Normal | -0.112 |  |

## River Water Level Charts by Station

### Magura (Kalu Ganga)

![Magura](images/stations/magura.png)

### Ellagawa (Kalu Ganga)

![Ellagawa](images/stations/ellagawa.png)

### Kalawellawa (Millakanda) (Kalu Ganga)

![Kalawellawa (Millakanda)](images/stations/kalawellawa-(millakanda).png)

### Rathnapura (Kalu Ganga)

![Rathnapura](images/stations/rathnapura.png)

### Baddegama (Gin Ganga)

![Baddegama](images/stations/baddegama.png)

### Deraniyagala (Kelani Ganga)

![Deraniyagala](images/stations/deraniyagala.png)

### Thanthirimale (Malwathu Oya)

![Thanthirimale](images/stations/thanthirimale.png)

### Weraganthota (Mahaweli Ganga)

![Weraganthota](images/stations/weraganthota.png)

### Wellawaya (Kirindi Oya)

![Wellawaya](images/stations/wellawaya.png)

### Nakkala (Kumbukkan Oya)

![Nakkala](images/stations/nakkala.png)

### Moragaswewa (Deduru Oya)

![Moragaswewa](images/stations/moragaswewa.png)

### Nawalapitiya (Mahaweli Ganga)

![Nawalapitiya](images/stations/nawalapitiya.png)

### Yaka Wewa (Ma Oya)

![Yaka Wewa](images/stations/yaka-wewa.png)

### Giriulla (Maha Oya)

![Giriulla](images/stations/giriulla.png)

### Horowpothana (Yan Oya)

![Horowpothana](images/stations/horowpothana.png)

### Galgamuwa (Mee Oya)

![Galgamuwa](images/stations/galgamuwa.png)

### Pitabeddara (Nilwala Ganga)

![Pitabeddara](images/stations/pitabeddara.png)

### Nagalagam Street (Kelani Ganga)

![Nagalagam Street](images/stations/nagalagam-street.png)

### Glencourse (Kelani Ganga)

![Glencourse](images/stations/glencourse.png)

### Moraketiya (Walawe Ganga)

![Moraketiya](images/stations/moraketiya.png)

### Siyambalanduwa (Heda Oya)

![Siyambalanduwa](images/stations/siyambalanduwa.png)

### Katharagama (Menik Ganga)

![Katharagama](images/stations/katharagama.png)

### Badalgama (Maha Oya)

![Badalgama](images/stations/badalgama.png)

### Holombuwa (Kelani Ganga)

![Holombuwa](images/stations/holombuwa.png)

### Kuda Oya (Kirindi Oya)

![Kuda Oya](images/stations/kuda-oya.png)

### Norwood (Kelani Ganga)

![Norwood](images/stations/norwood.png)

### Thanamalwila (Kirindi Oya)

![Thanamalwila](images/stations/thanamalwila.png)

### Urawa (Nilwala Ganga)

![Urawa](images/stations/urawa.png)

### Dunamale (Aththanagalu Oya)

![Dunamale](images/stations/dunamale.png)

### Thaldena (Mahaweli Ganga)

![Thaldena](images/stations/thaldena.png)

### Padiyathalawa (Maduru Oya)

![Padiyathalawa](images/stations/padiyathalawa.png)

### Kithulgala (Kelani Ganga)

![Kithulgala](images/stations/kithulgala.png)

### Panadugama (Nilwala Ganga)

![Panadugama](images/stations/panadugama.png)

### Peradeniya (Mahaweli Ganga)

![Peradeniya](images/stations/peradeniya.png)

### Thalgahagoda (Nilwala Ganga)

![Thalgahagoda](images/stations/thalgahagoda.png)

### Hanwella (Kelani Ganga)

![Hanwella](images/stations/hanwella.png)

### Manampitiya (Mahaweli Ganga)

![Manampitiya](images/stations/manampitiya.png)

### Thawalama (Gin Ganga)

![Thawalama](images/stations/thawalama.png)

### Putupaula (Kalu Ganga)

![Putupaula](images/stations/putupaula.png)

![Maintainer](https://img.shields.io/badge/maintainer-nuuuwan-red)
![MadeWith](https://img.shields.io/badge/made_with-python-blue)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)