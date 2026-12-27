# lk_irrigation 🇱🇰

![Status: Live](https://img.shields.io/badge/status-live-brightgreen)
![LastUpdated](https://img.shields.io/badge/last_updated-2026--12--28_02:28:06-green)

Realtime Data about *River Water Levels* in Sri Lanka, from the [Irrigation Deptartment](https://www.irrigation.gov.lk)'s [Hydrology and Disaster Management](https://www.irrigation.gov.lk/web/index.php?option=com_content&view=article&id=27&Itemid=128&lang=en) Division.

- [Complete Dataset](data/rwlds) with **354,444 measurements** from **39** stations.
- [Scrape and load logic](src/lk_irrigation/rwld/RiverWaterLevelDataLoadMixin.py)
- [Original Data source](https://www.arcgis.com/apps/dashboards/2cffe83c9ff5497d97375498bdf3ff38)

🇱🇰 River water alerts: No active alerts.
Source: Sri Lanka Irrigation Department https://www.irrigation.gov.lk
Repo: https://github.com/nuuuwan/lk_irrigation
## River Water Level Map

![River Water Level Map](images/map.png)

## Latest measurements

*There were **22** measurements in the last **1 hour**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-28 02:28:06 | Thawalama (Gin Ganga) | 2.15 | 🟢 Normal | -0.077 |  |
| 2026-12-28 02:18:26 | Horowpothana (Yan Oya) | 2.16 | 🟢 Normal | 0.005 |  |
| 2026-12-28 02:17:59 | Yaka Wewa (Ma Oya) | 0.55 | 🟢 Normal | 2.182 | 🔺 Rising |
| 2026-12-28 02:17:26 | Yaka Wewa (Ma Oya) | 0.53 | 🟢 Normal | 2.182 | 🔺 Rising |
| 2026-12-28 02:11:52 | Hanwella (Kelani Ganga) | 0.65 | 🟢 Normal | -0.010 |  |
| 2026-12-28 02:10:18 | Kithulgala (Kelani Ganga) | 1.67 | 🟢 Normal | 0.000 |  |
| 2026-12-28 02:07:14 | Giriulla (Maha Oya) | 1.17 | 🟢 Normal | 0.000 |  |
| 2026-12-28 02:05:50 | Dunamale (Aththanagalu Oya) | 1.05 | 🟢 Normal | -0.031 |  |
| 2026-12-28 02:05:19 | Katharagama (Menik Ganga) | 0.21 | 🟢 Normal | 0.000 |  |
| 2026-12-28 02:04:17 | Nawalapitiya (Mahaweli Ganga) | 1.00 | 🟢 Normal | -0.019 |  |
| 2026-12-28 02:03:18 | Ellagawa (Kalu Ganga) | 5.98 | 🟢 Normal | 0.184 | 🔺 Rising |
| 2026-12-28 02:03:07 | Badalgama (Maha Oya) | 2.32 | 🟢 Normal | 0.000 |  |
| 2026-12-28 02:03:04 | Nagalagam Street (Kelani Ganga) | 0.52 | 🟢 Normal | 0.060 | 🔺 Rising |
| 2026-12-28 02:03:00 | Thalgahagoda (Nilwala Ganga) | 0.48 | 🟢 Normal | -0.023 |  |
| 2026-12-28 02:02:56 | Deraniyagala (Kelani Ganga) | 0.78 | 🟢 Normal | -0.075 |  |
| 2026-12-28 02:02:34 | Kalawellawa (Millakanda) (Kalu Ganga) | 3.42 | 🟢 Normal | 0.111 | 🔺 Rising |
| 2026-12-28 02:02:15 | Glencourse (Kelani Ganga) | 9.00 | 🟢 Normal | 0.040 | 🔺 Rising |
| 2026-12-28 02:01:59 | Peradeniya (Mahaweli Ganga) | 2.05 | 🟢 Normal | -0.040 |  |
| 2026-12-28 02:01:49 | Siyambalanduwa (Heda Oya) | 1.16 | 🟢 Normal | -0.010 |  |
| 2026-12-28 02:01:15 | Rathnapura (Kalu Ganga) | 3.11 | 🟢 Normal | -0.164 |  |
| 2026-12-28 02:01:06 | Moragaswewa (Deduru Oya) | 1.07 | 🟢 Normal | 0.000 |  |
| 2026-12-28 02:00:47 | Nakkala (Kumbukkan Oya) | 1.32 | 🟢 Normal | -0.068 |  |

## Latest by Station

*⌛ = Latest measurement is older than **24 hours**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-28 02:17:59 | Yaka Wewa (Ma Oya) | 0.55 | 🟢 Normal | 2.182 | 🔺 Rising |
| 2026-12-28 01:00:30 | Magura (Kalu Ganga) | 3.34 | 🟢 Normal | 0.293 | 🔺 Rising |
| 2026-12-28 02:03:18 | Ellagawa (Kalu Ganga) | 5.98 | 🟢 Normal | 0.184 | 🔺 Rising |
| 2026-12-28 02:02:34 | Kalawellawa (Millakanda) (Kalu Ganga) | 3.42 | 🟢 Normal | 0.111 | 🔺 Rising |
| 2026-12-28 01:11:25 | Baddegama (Gin Ganga) | 1.58 | 🟢 Normal | 0.110 | 🔺 Rising |
| 2026-12-28 01:12:09 | Putupaula (Kalu Ganga) | 0.63 | 🟢 Normal | 0.060 | 🔺 Rising |
| 2026-12-28 02:03:04 | Nagalagam Street (Kelani Ganga) | 0.52 | 🟢 Normal | 0.060 | 🔺 Rising |
| 2026-12-28 02:02:15 | Glencourse (Kelani Ganga) | 9.00 | 🟢 Normal | 0.040 | 🔺 Rising |
| 2026-12-27 18:00:31 | Thanthirimale (Malwathu Oya) | 1.31 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-28 02:18:26 | Horowpothana (Yan Oya) | 2.16 | 🟢 Normal | 0.005 |  |
| 2026-12-28 02:10:18 | Kithulgala (Kelani Ganga) | 1.67 | 🟢 Normal | 0.000 |  |
| 2026-12-27 18:02:35 | Weraganthota (Mahaweli Ganga) | -1.18 | 🟢 Normal | 0.000 |  |
| 2026-12-28 01:01:16 | Wellawaya (Kirindi Oya) | 1.28 | 🟢 Normal | 0.000 |  |
| 2026-12-28 02:01:06 | Moragaswewa (Deduru Oya) | 1.07 | 🟢 Normal | 0.000 |  |
| 2026-12-28 02:07:14 | Giriulla (Maha Oya) | 1.17 | 🟢 Normal | 0.000 |  |
| 2026-12-27 18:01:45 | Galgamuwa (Mee Oya) | 0.23 | 🟢 Normal | 0.000 |  |
| 2026-12-27 23:21:48 | Pitabeddara (Nilwala Ganga) | 1.13 | 🟢 Normal | 0.000 |  |
| 2026-12-28 01:01:13 | Padiyathalawa (Maduru Oya) | 1.17 | 🟢 Normal | 0.000 |  |
| 2026-12-28 01:00:29 | Moraketiya (Walawe Ganga) | 1.02 | 🟢 Normal | 0.000 |  |
| 2026-12-28 00:06:56 | Thaldena (Mahaweli Ganga) | 0.81 | 🟢 Normal | 0.000 |  |
| 2026-12-28 02:05:19 | Katharagama (Menik Ganga) | 0.21 | 🟢 Normal | 0.000 |  |
| 2026-12-28 02:03:07 | Badalgama (Maha Oya) | 2.32 | 🟢 Normal | 0.000 |  |
| 2026-12-28 01:12:34 | Holombuwa (Kelani Ganga) | 0.46 | 🟢 Normal | 0.000 |  |
| 2026-12-28 00:06:36 | Thanamalwila (Kirindi Oya) | 1.31 | 🟢 Normal | 0.000 |  |
| 2026-12-27 23:12:07 | Norwood (Kelani Ganga) | 0.85 | 🟢 Normal | -0.009 |  |
| 2026-12-28 00:06:55 | Kuda Oya (Kirindi Oya) | 1.39 | 🟢 Normal | -0.009 |  |
| 2026-12-28 02:11:52 | Hanwella (Kelani Ganga) | 0.65 | 🟢 Normal | -0.010 |  |
| 2026-12-28 02:01:49 | Siyambalanduwa (Heda Oya) | 1.16 | 🟢 Normal | -0.010 |  |
| 2026-12-28 02:04:17 | Nawalapitiya (Mahaweli Ganga) | 1.00 | 🟢 Normal | -0.019 |  |
| 2026-12-28 02:03:00 | Thalgahagoda (Nilwala Ganga) | 0.48 | 🟢 Normal | -0.023 |  |
| 2026-12-28 01:18:09 | Panadugama (Nilwala Ganga) | 3.11 | 🟢 Normal | -0.027 |  |
| 2026-12-28 02:05:50 | Dunamale (Aththanagalu Oya) | 1.05 | 🟢 Normal | -0.031 |  |
| 2026-12-28 02:01:59 | Peradeniya (Mahaweli Ganga) | 2.05 | 🟢 Normal | -0.040 |  |
| 2026-12-28 01:02:14 | Manampitiya (Mahaweli Ganga) | 2.02 | 🟢 Normal | -0.040 |  |
| 2026-12-28 02:00:47 | Nakkala (Kumbukkan Oya) | 1.32 | 🟢 Normal | -0.068 |  |
| 2026-12-28 02:02:56 | Deraniyagala (Kelani Ganga) | 0.78 | 🟢 Normal | -0.075 |  |
| 2026-12-28 02:28:06 | Thawalama (Gin Ganga) | 2.15 | 🟢 Normal | -0.077 |  |
| 2026-12-28 02:01:15 | Rathnapura (Kalu Ganga) | 3.11 | 🟢 Normal | -0.164 |  |
| 2026-12-28 01:19:27 | Urawa (Nilwala Ganga) | 0.73 | 🟢 Normal | -49.315 |  |

## River Water Level Charts by Station

### Yaka Wewa (Ma Oya)

![Yaka Wewa](images/stations/yaka-wewa.png)

### Magura (Kalu Ganga)

![Magura](images/stations/magura.png)

### Ellagawa (Kalu Ganga)

![Ellagawa](images/stations/ellagawa.png)

### Kalawellawa (Millakanda) (Kalu Ganga)

![Kalawellawa (Millakanda)](images/stations/kalawellawa-(millakanda).png)

### Baddegama (Gin Ganga)

![Baddegama](images/stations/baddegama.png)

### Putupaula (Kalu Ganga)

![Putupaula](images/stations/putupaula.png)

### Nagalagam Street (Kelani Ganga)

![Nagalagam Street](images/stations/nagalagam-street.png)

### Glencourse (Kelani Ganga)

![Glencourse](images/stations/glencourse.png)

### Thanthirimale (Malwathu Oya)

![Thanthirimale](images/stations/thanthirimale.png)

### Horowpothana (Yan Oya)

![Horowpothana](images/stations/horowpothana.png)

### Kithulgala (Kelani Ganga)

![Kithulgala](images/stations/kithulgala.png)

### Weraganthota (Mahaweli Ganga)

![Weraganthota](images/stations/weraganthota.png)

### Wellawaya (Kirindi Oya)

![Wellawaya](images/stations/wellawaya.png)

### Moragaswewa (Deduru Oya)

![Moragaswewa](images/stations/moragaswewa.png)

### Giriulla (Maha Oya)

![Giriulla](images/stations/giriulla.png)

### Galgamuwa (Mee Oya)

![Galgamuwa](images/stations/galgamuwa.png)

### Pitabeddara (Nilwala Ganga)

![Pitabeddara](images/stations/pitabeddara.png)

### Padiyathalawa (Maduru Oya)

![Padiyathalawa](images/stations/padiyathalawa.png)

### Moraketiya (Walawe Ganga)

![Moraketiya](images/stations/moraketiya.png)

### Thaldena (Mahaweli Ganga)

![Thaldena](images/stations/thaldena.png)

### Katharagama (Menik Ganga)

![Katharagama](images/stations/katharagama.png)

### Badalgama (Maha Oya)

![Badalgama](images/stations/badalgama.png)

### Holombuwa (Kelani Ganga)

![Holombuwa](images/stations/holombuwa.png)

### Thanamalwila (Kirindi Oya)

![Thanamalwila](images/stations/thanamalwila.png)

### Norwood (Kelani Ganga)

![Norwood](images/stations/norwood.png)

### Kuda Oya (Kirindi Oya)

![Kuda Oya](images/stations/kuda-oya.png)

### Hanwella (Kelani Ganga)

![Hanwella](images/stations/hanwella.png)

### Siyambalanduwa (Heda Oya)

![Siyambalanduwa](images/stations/siyambalanduwa.png)

### Nawalapitiya (Mahaweli Ganga)

![Nawalapitiya](images/stations/nawalapitiya.png)

### Thalgahagoda (Nilwala Ganga)

![Thalgahagoda](images/stations/thalgahagoda.png)

### Panadugama (Nilwala Ganga)

![Panadugama](images/stations/panadugama.png)

### Dunamale (Aththanagalu Oya)

![Dunamale](images/stations/dunamale.png)

### Peradeniya (Mahaweli Ganga)

![Peradeniya](images/stations/peradeniya.png)

### Manampitiya (Mahaweli Ganga)

![Manampitiya](images/stations/manampitiya.png)

### Nakkala (Kumbukkan Oya)

![Nakkala](images/stations/nakkala.png)

### Deraniyagala (Kelani Ganga)

![Deraniyagala](images/stations/deraniyagala.png)

### Thawalama (Gin Ganga)

![Thawalama](images/stations/thawalama.png)

### Rathnapura (Kalu Ganga)

![Rathnapura](images/stations/rathnapura.png)

### Urawa (Nilwala Ganga)

![Urawa](images/stations/urawa.png)

![Maintainer](https://img.shields.io/badge/maintainer-nuuuwan-red)
![MadeWith](https://img.shields.io/badge/made_with-python-blue)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)