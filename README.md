# lk_irrigation 🇱🇰

![Status: Live](https://img.shields.io/badge/status-live-brightgreen)
![LastUpdated](https://img.shields.io/badge/last_updated-2026--12--28_05:15:31-green)

Realtime Data about *River Water Levels* in Sri Lanka, from the [Irrigation Deptartment](https://www.irrigation.gov.lk)'s [Hydrology and Disaster Management](https://www.irrigation.gov.lk/web/index.php?option=com_content&view=article&id=27&Itemid=128&lang=en) Division.

- [Complete Dataset](data/rwlds) with **354,553 measurements** from **39** stations.
- [Scrape and load logic](src/lk_irrigation/rwld/RiverWaterLevelDataLoadMixin.py)
- [Original Data source](https://www.arcgis.com/apps/dashboards/2cffe83c9ff5497d97375498bdf3ff38)

🇱🇰 River water alerts: No active alerts.
Source: Sri Lanka Irrigation Department https://www.irrigation.gov.lk
Repo: https://github.com/nuuuwan/lk_irrigation
## River Water Level Map

![River Water Level Map](images/map.png)

## Latest measurements

*There were **30** measurements in the last **1 hour**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-28 05:15:31 | Thaldena (Mahaweli Ganga) | 0.79 | 🟢 Normal | 0.000 |  |
| 2026-12-28 05:13:36 | Dunamale (Aththanagalu Oya) | 1.01 | 🟢 Normal | 0.000 |  |
| 2026-12-28 05:10:12 | Moraketiya (Walawe Ganga) | 1.02 | 🟢 Normal | 0.000 |  |
| 2026-12-28 05:08:34 | Kalawellawa (Millakanda) (Kalu Ganga) | 4.25 | 🟢 Normal | 0.392 | 🔺 Rising |
| 2026-12-28 05:08:27 | Siyambalanduwa (Heda Oya) | 1.15 | 🟢 Normal | 0.000 |  |
| 2026-12-28 05:08:23 | Thawalama (Gin Ganga) | 1.92 | 🟢 Normal | -0.045 |  |
| 2026-12-28 05:08:14 | Putupaula (Kalu Ganga) | 0.95 | 🟢 Normal | 0.095 | 🔺 Rising |
| 2026-12-28 05:07:43 | Magura (Kalu Ganga) | 3.82 | 🟢 Normal | 0.085 | 🔺 Rising |
| 2026-12-28 05:06:14 | Rathnapura (Kalu Ganga) | 2.60 | 🟢 Normal | -0.157 |  |
| 2026-12-28 05:05:58 | Giriulla (Maha Oya) | 1.15 | 🟢 Normal | -0.010 |  |
| 2026-12-28 05:05:56 | Holombuwa (Kelani Ganga) | 0.45 | 🟢 Normal | 0.000 |  |
| 2026-12-28 05:05:51 | Nagalagam Street (Kelani Ganga) | 0.43 | 🟢 Normal | -0.059 |  |
| 2026-12-28 05:05:15 | Katharagama (Menik Ganga) | 0.21 | 🟢 Normal | 0.000 |  |
| 2026-12-28 05:05:14 | Hanwella (Kelani Ganga) | 0.79 | 🟢 Normal | 0.132 | 🔺 Rising |
| 2026-12-28 05:05:10 | Ellagawa (Kalu Ganga) | 6.25 | 🟢 Normal | 90.000 | 🔺 Rising |
| 2026-12-28 05:05:08 | Ellagawa (Kalu Ganga) | 6.20 | 🟢 Normal | 90.000 | 🔺 Rising |
| 2026-12-28 05:04:52 | Deraniyagala (Kelani Ganga) | 0.73 | 🟢 Normal | -0.079 |  |
| 2026-12-28 05:04:49 | Thanamalwila (Kirindi Oya) | 1.29 | 🟢 Normal | -0.010 |  |
| 2026-12-28 05:04:42 | Manampitiya (Mahaweli Ganga) | 1.93 | 🟢 Normal | -0.019 |  |
| 2026-12-28 05:04:27 | Nawalapitiya (Mahaweli Ganga) | 0.99 | 🟢 Normal | 0.000 |  |
| 2026-12-28 05:03:28 | Kithulgala (Kelani Ganga) | 1.63 | 🟢 Normal | -0.005 |  |
| 2026-12-28 05:02:51 | Urawa (Nilwala Ganga) | 0.72 | 🟢 Normal | 0.000 |  |
| 2026-12-28 05:02:48 | Horowpothana (Yan Oya) | 2.18 | 🟢 Normal | 0.017 | 🔺 Rising |
| 2026-12-28 05:02:34 | Yaka Wewa (Ma Oya) | 0.55 | 🟢 Normal | 0.000 |  |
| 2026-12-28 05:02:26 | Glencourse (Kelani Ganga) | 9.73 | 🟢 Normal | 0.000 |  |
| 2026-12-28 05:02:25 | Norwood (Kelani Ganga) | 0.75 | 🟢 Normal | -0.050 |  |
| 2026-12-28 05:02:17 | Badalgama (Maha Oya) | 2.31 | 🟢 Normal | 0.000 |  |
| 2026-12-28 05:01:32 | Holombuwa (Kelani Ganga) | 0.45 | 🟢 Normal | 0.000 |  |
| 2026-12-28 05:01:25 | Padiyathalawa (Maduru Oya) | 1.15 | 🟢 Normal | -0.005 |  |
| 2026-12-28 05:01:07 | Nakkala (Kumbukkan Oya) | 1.31 | 🟢 Normal | 0.000 |  |

## Latest by Station

*⌛ = Latest measurement is older than **24 hours**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-28 05:05:10 | Ellagawa (Kalu Ganga) | 6.25 | 🟢 Normal | 90.000 | 🔺 Rising |
| 2026-12-28 05:08:34 | Kalawellawa (Millakanda) (Kalu Ganga) | 4.25 | 🟢 Normal | 0.392 | 🔺 Rising |
| 2026-12-28 05:05:14 | Hanwella (Kelani Ganga) | 0.79 | 🟢 Normal | 0.132 | 🔺 Rising |
| 2026-12-28 04:10:48 | Baddegama (Gin Ganga) | 1.85 | 🟢 Normal | 0.100 | 🔺 Rising |
| 2026-12-28 05:08:14 | Putupaula (Kalu Ganga) | 0.95 | 🟢 Normal | 0.095 | 🔺 Rising |
| 2026-12-28 05:07:43 | Magura (Kalu Ganga) | 3.82 | 🟢 Normal | 0.085 | 🔺 Rising |
| 2026-12-28 05:00:09 | Thalgahagoda (Nilwala Ganga) | 0.52 | 🟢 Normal | 0.023 | 🔺 Rising |
| 2026-12-28 05:02:48 | Horowpothana (Yan Oya) | 2.18 | 🟢 Normal | 0.017 | 🔺 Rising |
| 2026-12-27 18:00:31 | Thanthirimale (Malwathu Oya) | 1.31 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-27 18:02:35 | Weraganthota (Mahaweli Ganga) | -1.18 | 🟢 Normal | 0.000 |  |
| 2026-12-28 05:00:12 | Wellawaya (Kirindi Oya) | 1.29 | 🟢 Normal | 0.000 |  |
| 2026-12-28 05:01:07 | Nakkala (Kumbukkan Oya) | 1.31 | 🟢 Normal | 0.000 |  |
| 2026-12-28 05:01:03 | Moragaswewa (Deduru Oya) | 1.06 | 🟢 Normal | 0.000 |  |
| 2026-12-28 05:04:27 | Nawalapitiya (Mahaweli Ganga) | 0.99 | 🟢 Normal | 0.000 |  |
| 2026-12-28 05:02:34 | Yaka Wewa (Ma Oya) | 0.55 | 🟢 Normal | 0.000 |  |
| 2026-12-27 18:01:45 | Galgamuwa (Mee Oya) | 0.23 | 🟢 Normal | 0.000 |  |
| 2026-12-27 23:21:48 | Pitabeddara (Nilwala Ganga) | 1.13 | 🟢 Normal | 0.000 |  |
| 2026-12-28 05:02:26 | Glencourse (Kelani Ganga) | 9.73 | 🟢 Normal | 0.000 |  |
| 2026-12-28 05:10:12 | Moraketiya (Walawe Ganga) | 1.02 | 🟢 Normal | 0.000 |  |
| 2026-12-28 05:08:27 | Siyambalanduwa (Heda Oya) | 1.15 | 🟢 Normal | 0.000 |  |
| 2026-12-28 05:13:36 | Dunamale (Aththanagalu Oya) | 1.01 | 🟢 Normal | 0.000 |  |
| 2026-12-28 05:15:31 | Thaldena (Mahaweli Ganga) | 0.79 | 🟢 Normal | 0.000 |  |
| 2026-12-28 05:05:15 | Katharagama (Menik Ganga) | 0.21 | 🟢 Normal | 0.000 |  |
| 2026-12-28 05:02:17 | Badalgama (Maha Oya) | 2.31 | 🟢 Normal | 0.000 |  |
| 2026-12-28 05:05:56 | Holombuwa (Kelani Ganga) | 0.45 | 🟢 Normal | 0.000 |  |
| 2026-12-28 05:02:51 | Urawa (Nilwala Ganga) | 0.72 | 🟢 Normal | 0.000 |  |
| 2026-12-28 04:01:12 | Kuda Oya (Kirindi Oya) | 1.39 | 🟢 Normal | 0.000 |  |
| 2026-12-28 05:03:28 | Kithulgala (Kelani Ganga) | 1.63 | 🟢 Normal | -0.005 |  |
| 2026-12-28 05:01:25 | Padiyathalawa (Maduru Oya) | 1.15 | 🟢 Normal | -0.005 |  |
| 2026-12-28 05:05:58 | Giriulla (Maha Oya) | 1.15 | 🟢 Normal | -0.010 |  |
| 2026-12-28 05:04:49 | Thanamalwila (Kirindi Oya) | 1.29 | 🟢 Normal | -0.010 |  |
| 2026-12-28 05:04:42 | Manampitiya (Mahaweli Ganga) | 1.93 | 🟢 Normal | -0.019 |  |
| 2026-12-28 05:08:23 | Thawalama (Gin Ganga) | 1.92 | 🟢 Normal | -0.045 |  |
| 2026-12-28 04:06:25 | Panadugama (Nilwala Ganga) | 3.05 | 🟢 Normal | -0.048 |  |
| 2026-12-28 05:02:25 | Norwood (Kelani Ganga) | 0.75 | 🟢 Normal | -0.050 |  |
| 2026-12-28 05:05:51 | Nagalagam Street (Kelani Ganga) | 0.43 | 🟢 Normal | -0.059 |  |
| 2026-12-28 05:00:43 | Peradeniya (Mahaweli Ganga) | 1.90 | 🟢 Normal | -0.060 |  |
| 2026-12-28 05:04:52 | Deraniyagala (Kelani Ganga) | 0.73 | 🟢 Normal | -0.079 |  |
| 2026-12-28 05:06:14 | Rathnapura (Kalu Ganga) | 2.60 | 🟢 Normal | -0.157 |  |

## River Water Level Charts by Station

### Ellagawa (Kalu Ganga)

![Ellagawa](images/stations/ellagawa.png)

### Kalawellawa (Millakanda) (Kalu Ganga)

![Kalawellawa (Millakanda)](images/stations/kalawellawa-(millakanda).png)

### Hanwella (Kelani Ganga)

![Hanwella](images/stations/hanwella.png)

### Baddegama (Gin Ganga)

![Baddegama](images/stations/baddegama.png)

### Putupaula (Kalu Ganga)

![Putupaula](images/stations/putupaula.png)

### Magura (Kalu Ganga)

![Magura](images/stations/magura.png)

### Thalgahagoda (Nilwala Ganga)

![Thalgahagoda](images/stations/thalgahagoda.png)

### Horowpothana (Yan Oya)

![Horowpothana](images/stations/horowpothana.png)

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

### Galgamuwa (Mee Oya)

![Galgamuwa](images/stations/galgamuwa.png)

### Pitabeddara (Nilwala Ganga)

![Pitabeddara](images/stations/pitabeddara.png)

### Glencourse (Kelani Ganga)

![Glencourse](images/stations/glencourse.png)

### Moraketiya (Walawe Ganga)

![Moraketiya](images/stations/moraketiya.png)

### Siyambalanduwa (Heda Oya)

![Siyambalanduwa](images/stations/siyambalanduwa.png)

### Dunamale (Aththanagalu Oya)

![Dunamale](images/stations/dunamale.png)

### Thaldena (Mahaweli Ganga)

![Thaldena](images/stations/thaldena.png)

### Katharagama (Menik Ganga)

![Katharagama](images/stations/katharagama.png)

### Badalgama (Maha Oya)

![Badalgama](images/stations/badalgama.png)

### Holombuwa (Kelani Ganga)

![Holombuwa](images/stations/holombuwa.png)

### Urawa (Nilwala Ganga)

![Urawa](images/stations/urawa.png)

### Kuda Oya (Kirindi Oya)

![Kuda Oya](images/stations/kuda-oya.png)

### Kithulgala (Kelani Ganga)

![Kithulgala](images/stations/kithulgala.png)

### Padiyathalawa (Maduru Oya)

![Padiyathalawa](images/stations/padiyathalawa.png)

### Giriulla (Maha Oya)

![Giriulla](images/stations/giriulla.png)

### Thanamalwila (Kirindi Oya)

![Thanamalwila](images/stations/thanamalwila.png)

### Manampitiya (Mahaweli Ganga)

![Manampitiya](images/stations/manampitiya.png)

### Thawalama (Gin Ganga)

![Thawalama](images/stations/thawalama.png)

### Panadugama (Nilwala Ganga)

![Panadugama](images/stations/panadugama.png)

### Norwood (Kelani Ganga)

![Norwood](images/stations/norwood.png)

### Nagalagam Street (Kelani Ganga)

![Nagalagam Street](images/stations/nagalagam-street.png)

### Peradeniya (Mahaweli Ganga)

![Peradeniya](images/stations/peradeniya.png)

### Deraniyagala (Kelani Ganga)

![Deraniyagala](images/stations/deraniyagala.png)

### Rathnapura (Kalu Ganga)

![Rathnapura](images/stations/rathnapura.png)

![Maintainer](https://img.shields.io/badge/maintainer-nuuuwan-red)
![MadeWith](https://img.shields.io/badge/made_with-python-blue)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)