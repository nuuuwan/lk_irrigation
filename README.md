# lk_irrigation 🇱🇰

![Status: Live](https://img.shields.io/badge/status-live-brightgreen)
![LastUpdated](https://img.shields.io/badge/last_updated-2026--12--21_06:11:11-green)

Realtime Data about *River Water Levels* in Sri Lanka, from the [Irrigation Deptartment](https://www.irrigation.gov.lk)'s [Hydrology and Disaster Management](https://www.irrigation.gov.lk/web/index.php?option=com_content&view=article&id=27&Itemid=128&lang=en) Division.

- [Complete Dataset](data/rwlds) with **348,309 measurements** from **39** stations.
- [Scrape and load logic](src/lk_irrigation/rwld/RiverWaterLevelDataLoadMixin.py)
- [Original Data source](https://www.arcgis.com/apps/dashboards/2cffe83c9ff5497d97375498bdf3ff38)

🇱🇰 River water alerts: No active alerts.
Source: Sri Lanka Irrigation Department https://www.irrigation.gov.lk
Repo: https://github.com/nuuuwan/lk_irrigation
## River Water Level Map

![River Water Level Map](images/map.png)

## Latest measurements

*There were **39** measurements in the last **1 hour**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-21 06:11:11 | Holombuwa (Kelani Ganga) | 0.55 | 🟢 Normal | -0.009 |  |
| 2026-12-21 06:09:59 | Thaldena (Mahaweli Ganga) | 0.83 | 🟢 Normal | -0.010 |  |
| 2026-12-21 06:09:08 | Thanamalwila (Kirindi Oya) | 1.06 | 🟢 Normal | -0.018 |  |
| 2026-12-21 06:08:03 | Deraniyagala (Kelani Ganga) | 0.55 | 🟢 Normal | 6.000 | 🔺 Rising |
| 2026-12-21 06:07:54 | Glencourse (Kelani Ganga) | 9.47 | 🟢 Normal | -0.038 |  |
| 2026-12-21 06:07:45 | Dunamale (Aththanagalu Oya) | 1.09 | 🟢 Normal | 0.000 |  |
| 2026-12-21 06:07:43 | Peradeniya (Mahaweli Ganga) | 1.92 | 🟢 Normal | -0.074 |  |
| 2026-12-21 06:07:39 | Deraniyagala (Kelani Ganga) | 0.51 | 🟢 Normal | 6.000 | 🔺 Rising |
| 2026-12-21 06:07:30 | Nagalagam Street (Kelani Ganga) | 0.30 | 🟢 Normal | -0.060 |  |
| 2026-12-21 06:06:42 | Wellawaya (Kirindi Oya) | 0.99 | 🟢 Normal | 0.000 |  |
| 2026-12-21 06:06:24 | Thawalama (Gin Ganga) | 1.49 | 🟢 Normal | -0.020 |  |
| 2026-12-21 06:05:40 | Baddegama (Gin Ganga) | 1.20 | 🟢 Normal | 0.000 |  |
| 2026-12-21 06:05:39 | Katharagama (Menik Ganga) | 0.44 | 🟢 Normal | 0.000 |  |
| 2026-12-21 06:05:29 | Ellagawa (Kalu Ganga) | 4.66 | 🟢 Normal | -0.010 |  |
| 2026-12-21 06:05:15 | Pitabeddara (Nilwala Ganga) | 1.17 | 🟢 Normal | 0.000 |  |
| 2026-12-21 06:05:07 | Urawa (Nilwala Ganga) | 0.92 | 🟢 Normal | 0.000 |  |
| 2026-12-21 06:04:49 | Padiyathalawa (Maduru Oya) | 0.97 | 🟢 Normal | 0.000 |  |
| 2026-12-21 06:04:48 | Padiyathalawa (Maduru Oya) | 0.97 | 🟢 Normal | 0.000 |  |
| 2026-12-21 06:04:09 | Moragaswewa (Deduru Oya) | 1.07 | 🟢 Normal | 0.000 |  |
| 2026-12-21 06:03:50 | Kithulgala (Kelani Ganga) | 1.62 | 🟢 Normal | 0.000 |  |
| 2026-12-21 06:03:26 | Badalgama (Maha Oya) | 2.54 | 🟢 Normal | -0.010 |  |
| 2026-12-21 06:03:23 | Norwood (Kelani Ganga) | 0.72 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-21 06:03:21 | Putupaula (Kalu Ganga) | 0.43 | 🟢 Normal | 0.042 | 🔺 Rising |
| 2026-12-21 06:03:12 | Pitabeddara (Nilwala Ganga) | 1.17 | 🟢 Normal | 0.000 |  |
| 2026-12-21 06:03:07 | Manampitiya (Mahaweli Ganga) | 2.37 | 🟢 Normal | -0.010 |  |
| 2026-12-21 06:02:53 | Siyambalanduwa (Heda Oya) | 0.84 | 🟢 Normal | -0.010 |  |
| 2026-12-21 06:02:20 | Weraganthota (Mahaweli Ganga) | -1.33 | 🟢 Normal | -0.002 |  |
| 2026-12-21 06:02:14 | Kalawellawa (Millakanda) (Kalu Ganga) | 2.22 | 🟢 Normal | -0.225 |  |
| 2026-12-21 06:01:57 | Horowpothana (Yan Oya) | 2.20 | 🟢 Normal | 0.000 |  |
| 2026-12-21 06:01:56 | Kuda Oya (Kirindi Oya) | 1.48 | 🟢 Normal | -0.010 |  |
| 2026-12-21 06:01:47 | Giriulla (Maha Oya) | 1.30 | 🟢 Normal | 0.000 |  |
| 2026-12-21 06:01:24 | Hanwella (Kelani Ganga) | 1.19 | 🟢 Normal | 0.020 | 🔺 Rising |
| 2026-12-21 06:01:23 | Rathnapura (Kalu Ganga) | 1.15 | 🟢 Normal | 0.000 |  |
| 2026-12-21 06:01:22 | Yaka Wewa (Ma Oya) | 0.58 | 🟢 Normal | 0.000 |  |
| 2026-12-21 06:01:19 | Nakkala (Kumbukkan Oya) | 1.19 | 🟢 Normal | -0.010 |  |
| 2026-12-21 06:00:42 | Nawalapitiya (Mahaweli Ganga) | 1.05 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-21 06:00:12 | Magura (Kalu Ganga) | 1.22 | 🟢 Normal | -0.010 |  |
| 2026-12-21 05:56:25 | Panadugama (Nilwala Ganga) | 3.45 | 🟢 Normal | -0.011 |  |
| 2026-12-21 05:51:35 | Kalawellawa (Millakanda) (Kalu Ganga) | 2.26 | 🟢 Normal | -0.225 |  |

## Latest by Station

*⌛ = Latest measurement is older than **24 hours**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-21 06:08:03 | Deraniyagala (Kelani Ganga) | 0.55 | 🟢 Normal | 6.000 | 🔺 Rising |
| 2026-12-21 06:03:21 | Putupaula (Kalu Ganga) | 0.43 | 🟢 Normal | 0.042 | 🔺 Rising |
| 2026-12-21 06:01:24 | Hanwella (Kelani Ganga) | 1.19 | 🟢 Normal | 0.020 | 🔺 Rising |
| 2026-12-21 04:00:35 | Thalgahagoda (Nilwala Ganga) | 0.78 | 🟢 Normal | 0.020 | 🔺 Rising |
| 2026-12-21 06:00:42 | Nawalapitiya (Mahaweli Ganga) | 1.05 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-21 06:03:23 | Norwood (Kelani Ganga) | 0.72 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-21 06:03:50 | Kithulgala (Kelani Ganga) | 1.62 | 🟢 Normal | 0.000 |  |
| 2026-12-21 06:06:42 | Wellawaya (Kirindi Oya) | 0.99 | 🟢 Normal | 0.000 |  |
| 2026-12-21 06:04:09 | Moragaswewa (Deduru Oya) | 1.07 | 🟢 Normal | 0.000 |  |
| 2026-12-21 06:01:22 | Yaka Wewa (Ma Oya) | 0.58 | 🟢 Normal | 0.000 |  |
| 2026-12-21 06:01:47 | Giriulla (Maha Oya) | 1.30 | 🟢 Normal | 0.000 |  |
| 2026-12-21 06:01:57 | Horowpothana (Yan Oya) | 2.20 | 🟢 Normal | 0.000 |  |
| 2026-12-20 18:06:08 | Galgamuwa (Mee Oya) | 0.39 | 🟢 Normal | 0.000 |  |
| 2026-12-21 06:05:15 | Pitabeddara (Nilwala Ganga) | 1.17 | 🟢 Normal | 0.000 |  |
| 2026-12-21 06:05:40 | Baddegama (Gin Ganga) | 1.20 | 🟢 Normal | 0.000 |  |
| 2026-12-21 06:04:49 | Padiyathalawa (Maduru Oya) | 0.97 | 🟢 Normal | 0.000 |  |
| 2026-12-21 06:07:45 | Dunamale (Aththanagalu Oya) | 1.09 | 🟢 Normal | 0.000 |  |
| 2026-12-21 06:05:39 | Katharagama (Menik Ganga) | 0.44 | 🟢 Normal | 0.000 |  |
| 2026-12-21 06:01:23 | Rathnapura (Kalu Ganga) | 1.15 | 🟢 Normal | 0.000 |  |
| 2026-12-21 06:05:07 | Urawa (Nilwala Ganga) | 0.92 | 🟢 Normal | 0.000 |  |
| 2026-12-21 06:02:20 | Weraganthota (Mahaweli Ganga) | -1.33 | 🟢 Normal | -0.002 |  |
| 2026-12-21 06:11:11 | Holombuwa (Kelani Ganga) | 0.55 | 🟢 Normal | -0.009 |  |
| 2026-12-21 06:02:53 | Siyambalanduwa (Heda Oya) | 0.84 | 🟢 Normal | -0.010 |  |
| 2026-12-21 06:03:07 | Manampitiya (Mahaweli Ganga) | 2.37 | 🟢 Normal | -0.010 |  |
| 2026-12-21 06:05:29 | Ellagawa (Kalu Ganga) | 4.66 | 🟢 Normal | -0.010 |  |
| 2026-12-21 06:01:56 | Kuda Oya (Kirindi Oya) | 1.48 | 🟢 Normal | -0.010 |  |
| 2026-12-21 06:01:19 | Nakkala (Kumbukkan Oya) | 1.19 | 🟢 Normal | -0.010 |  |
| 2026-12-21 06:03:26 | Badalgama (Maha Oya) | 2.54 | 🟢 Normal | -0.010 |  |
| 2026-12-21 06:09:59 | Thaldena (Mahaweli Ganga) | 0.83 | 🟢 Normal | -0.010 |  |
| 2026-12-21 06:00:12 | Magura (Kalu Ganga) | 1.22 | 🟢 Normal | -0.010 |  |
| 2026-12-21 05:56:25 | Panadugama (Nilwala Ganga) | 3.45 | 🟢 Normal | -0.011 |  |
| 2026-12-21 06:09:08 | Thanamalwila (Kirindi Oya) | 1.06 | 🟢 Normal | -0.018 |  |
| 2026-12-21 06:06:24 | Thawalama (Gin Ganga) | 1.49 | 🟢 Normal | -0.020 |  |
| 2026-12-20 18:02:09 | Thanthirimale (Malwathu Oya) | 1.88 | 🟢 Normal | -0.021 |  |
| 2026-12-21 05:01:58 | Moraketiya (Walawe Ganga) | 1.70 | 🟢 Normal | -0.025 |  |
| 2026-12-21 06:07:54 | Glencourse (Kelani Ganga) | 9.47 | 🟢 Normal | -0.038 |  |
| 2026-12-21 06:07:30 | Nagalagam Street (Kelani Ganga) | 0.30 | 🟢 Normal | -0.060 |  |
| 2026-12-21 06:07:43 | Peradeniya (Mahaweli Ganga) | 1.92 | 🟢 Normal | -0.074 |  |
| 2026-12-21 06:02:14 | Kalawellawa (Millakanda) (Kalu Ganga) | 2.22 | 🟢 Normal | -0.225 |  |

## River Water Level Charts by Station

### Deraniyagala (Kelani Ganga)

![Deraniyagala](images/stations/deraniyagala.png)

### Putupaula (Kalu Ganga)

![Putupaula](images/stations/putupaula.png)

### Hanwella (Kelani Ganga)

![Hanwella](images/stations/hanwella.png)

### Thalgahagoda (Nilwala Ganga)

![Thalgahagoda](images/stations/thalgahagoda.png)

### Nawalapitiya (Mahaweli Ganga)

![Nawalapitiya](images/stations/nawalapitiya.png)

### Norwood (Kelani Ganga)

![Norwood](images/stations/norwood.png)

### Kithulgala (Kelani Ganga)

![Kithulgala](images/stations/kithulgala.png)

### Wellawaya (Kirindi Oya)

![Wellawaya](images/stations/wellawaya.png)

### Moragaswewa (Deduru Oya)

![Moragaswewa](images/stations/moragaswewa.png)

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

### Baddegama (Gin Ganga)

![Baddegama](images/stations/baddegama.png)

### Padiyathalawa (Maduru Oya)

![Padiyathalawa](images/stations/padiyathalawa.png)

### Dunamale (Aththanagalu Oya)

![Dunamale](images/stations/dunamale.png)

### Katharagama (Menik Ganga)

![Katharagama](images/stations/katharagama.png)

### Rathnapura (Kalu Ganga)

![Rathnapura](images/stations/rathnapura.png)

### Urawa (Nilwala Ganga)

![Urawa](images/stations/urawa.png)

### Weraganthota (Mahaweli Ganga)

![Weraganthota](images/stations/weraganthota.png)

### Holombuwa (Kelani Ganga)

![Holombuwa](images/stations/holombuwa.png)

### Siyambalanduwa (Heda Oya)

![Siyambalanduwa](images/stations/siyambalanduwa.png)

### Manampitiya (Mahaweli Ganga)

![Manampitiya](images/stations/manampitiya.png)

### Ellagawa (Kalu Ganga)

![Ellagawa](images/stations/ellagawa.png)

### Kuda Oya (Kirindi Oya)

![Kuda Oya](images/stations/kuda-oya.png)

### Nakkala (Kumbukkan Oya)

![Nakkala](images/stations/nakkala.png)

### Badalgama (Maha Oya)

![Badalgama](images/stations/badalgama.png)

### Thaldena (Mahaweli Ganga)

![Thaldena](images/stations/thaldena.png)

### Magura (Kalu Ganga)

![Magura](images/stations/magura.png)

### Panadugama (Nilwala Ganga)

![Panadugama](images/stations/panadugama.png)

### Thanamalwila (Kirindi Oya)

![Thanamalwila](images/stations/thanamalwila.png)

### Thawalama (Gin Ganga)

![Thawalama](images/stations/thawalama.png)

### Thanthirimale (Malwathu Oya)

![Thanthirimale](images/stations/thanthirimale.png)

### Moraketiya (Walawe Ganga)

![Moraketiya](images/stations/moraketiya.png)

### Glencourse (Kelani Ganga)

![Glencourse](images/stations/glencourse.png)

### Nagalagam Street (Kelani Ganga)

![Nagalagam Street](images/stations/nagalagam-street.png)

### Peradeniya (Mahaweli Ganga)

![Peradeniya](images/stations/peradeniya.png)

### Kalawellawa (Millakanda) (Kalu Ganga)

![Kalawellawa (Millakanda)](images/stations/kalawellawa-(millakanda).png)

![Maintainer](https://img.shields.io/badge/maintainer-nuuuwan-red)
![MadeWith](https://img.shields.io/badge/made_with-python-blue)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)