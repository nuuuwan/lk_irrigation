# lk_irrigation 🇱🇰

![Status: Live](https://img.shields.io/badge/status-live-brightgreen)
![LastUpdated](https://img.shields.io/badge/last_updated-2026--12--20_07:03:31-green)

Realtime Data about *River Water Levels* in Sri Lanka, from the [Irrigation Deptartment](https://www.irrigation.gov.lk)'s [Hydrology and Disaster Management](https://www.irrigation.gov.lk/web/index.php?option=com_content&view=article&id=27&Itemid=128&lang=en) Division.

- [Complete Dataset](data/rwlds) with **347,445 measurements** from **39** stations.
- [Scrape and load logic](src/lk_irrigation/rwld/RiverWaterLevelDataLoadMixin.py)
- [Original Data source](https://www.arcgis.com/apps/dashboards/2cffe83c9ff5497d97375498bdf3ff38)

🇱🇰 River water alerts: No active alerts.
Source: Sri Lanka Irrigation Department https://www.irrigation.gov.lk
Repo: https://github.com/nuuuwan/lk_irrigation
## River Water Level Map

![River Water Level Map](images/map.png)

## Latest measurements

*There were **17** measurements in the last **1 hour**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-20 07:03:31 | Nagalagam Street (Kelani Ganga) | 0.30 | 🟢 Normal | 0.000 |  |
| 2026-12-20 07:03:31 | Siyambalanduwa (Heda Oya) | 0.97 | 🟢 Normal | 0.086 | 🔺 Rising |
| 2026-12-20 07:03:21 | Hanwella (Kelani Ganga) | 1.38 | 🟢 Normal | -0.021 |  |
| 2026-12-20 07:03:18 | Badalgama (Maha Oya) | 2.60 | 🟢 Normal | 0.000 |  |
| 2026-12-20 07:03:15 | Moraketiya (Walawe Ganga) | 1.80 | 🟢 Normal | 0.000 |  |
| 2026-12-20 07:03:10 | Peradeniya (Mahaweli Ganga) | 2.28 | 🟢 Normal | -0.091 |  |
| 2026-12-20 07:03:10 | Deraniyagala (Kelani Ganga) | 0.51 | 🟢 Normal | -0.058 |  |
| 2026-12-20 07:03:09 | Thanthirimale (Malwathu Oya) | 1.95 | 🟢 Normal | -0.002 |  |
| 2026-12-20 07:02:55 | Holombuwa (Kelani Ganga) | 0.60 | 🟢 Normal | 0.000 |  |
| 2026-12-20 07:02:41 | Horowpothana (Yan Oya) | 2.13 | 🟢 Normal | 0.000 |  |
| 2026-12-20 07:02:41 | Ellagawa (Kalu Ganga) | 4.74 | 🟢 Normal | -0.036 |  |
| 2026-12-20 07:02:37 | Manampitiya (Mahaweli Ganga) | 2.51 | 🟢 Normal | 0.000 |  |
| 2026-12-20 07:02:09 | Kuda Oya (Kirindi Oya) | 1.50 | 🟢 Normal | 0.000 |  |
| 2026-12-20 07:01:57 | Magura (Kalu Ganga) | 1.26 | 🟢 Normal | 0.000 |  |
| 2026-12-20 07:01:40 | Yaka Wewa (Ma Oya) | 0.58 | 🟢 Normal | 0.000 |  |
| 2026-12-20 07:01:30 | Thanamalwila (Kirindi Oya) | 1.04 | 🟢 Normal | 0.050 | 🔺 Rising |
| 2026-12-20 07:00:15 | Nawalapitiya (Mahaweli Ganga) | 1.07 | 🟢 Normal | 0.000 |  |

## Latest by Station

*⌛ = Latest measurement is older than **24 hours**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-20 06:10:53 | Kithulgala (Kelani Ganga) | 1.80 | 🟢 Normal | 0.222 | 🔺 Rising |
| 2026-12-20 06:05:18 | Thaldena (Mahaweli Ganga) | 1.09 | 🟢 Normal | 0.131 | 🔺 Rising |
| 2026-12-20 07:03:31 | Siyambalanduwa (Heda Oya) | 0.97 | 🟢 Normal | 0.086 | 🔺 Rising |
| 2026-12-20 06:06:40 | Putupaula (Kalu Ganga) | 0.50 | 🟢 Normal | 0.060 | 🔺 Rising |
| 2026-12-20 07:01:30 | Thanamalwila (Kirindi Oya) | 1.04 | 🟢 Normal | 0.050 | 🔺 Rising |
| 2026-12-20 06:04:33 | Katharagama (Menik Ganga) | 0.56 | 🟢 Normal | 0.032 | 🔺 Rising |
| 2026-12-20 06:09:16 | Baddegama (Gin Ganga) | 1.21 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-20 06:02:53 | Wellawaya (Kirindi Oya) | 0.98 | 🟢 Normal | 0.000 |  |
| 2026-12-20 06:01:15 | Nakkala (Kumbukkan Oya) | 1.24 | 🟢 Normal | 0.000 |  |
| 2026-12-20 06:02:05 | Moragaswewa (Deduru Oya) | 1.11 | 🟢 Normal | 0.000 |  |
| 2026-12-20 07:00:15 | Nawalapitiya (Mahaweli Ganga) | 1.07 | 🟢 Normal | 0.000 |  |
| 2026-12-20 07:01:40 | Yaka Wewa (Ma Oya) | 0.58 | 🟢 Normal | 0.000 |  |
| 2026-12-20 06:03:43 | Giriulla (Maha Oya) | 1.38 | 🟢 Normal | 0.000 |  |
| 2026-12-20 07:02:41 | Horowpothana (Yan Oya) | 2.13 | 🟢 Normal | 0.000 |  |
| 2026-12-20 07:01:57 | Magura (Kalu Ganga) | 1.26 | 🟢 Normal | 0.000 |  |
| 2026-12-20 06:07:29 | Norwood (Kelani Ganga) | 0.73 | 🟢 Normal | 0.000 |  |
| 2026-12-20 07:03:31 | Nagalagam Street (Kelani Ganga) | 0.30 | 🟢 Normal | 0.000 |  |
| 2026-12-20 07:03:15 | Moraketiya (Walawe Ganga) | 1.80 | 🟢 Normal | 0.000 |  |
| 2026-12-20 07:03:18 | Badalgama (Maha Oya) | 2.60 | 🟢 Normal | 0.000 |  |
| 2026-12-20 07:02:55 | Holombuwa (Kelani Ganga) | 0.60 | 🟢 Normal | 0.000 |  |
| 2026-12-20 07:02:37 | Manampitiya (Mahaweli Ganga) | 2.51 | 🟢 Normal | 0.000 |  |
| 2026-12-20 06:10:26 | Thalgahagoda (Nilwala Ganga) | 0.85 | 🟢 Normal | 0.000 |  |
| 2026-12-20 07:02:09 | Kuda Oya (Kirindi Oya) | 1.50 | 🟢 Normal | 0.000 |  |
| 2026-12-20 07:03:09 | Thanthirimale (Malwathu Oya) | 1.95 | 🟢 Normal | -0.002 |  |
| 2026-12-20 06:19:52 | Galgamuwa (Mee Oya) | 0.40 | 🟢 Normal | -0.002 |  |
| 2026-12-20 06:00:09 | Rathnapura (Kalu Ganga) | 1.23 | 🟢 Normal | -0.005 |  |
| 2026-12-20 06:09:06 | Urawa (Nilwala Ganga) | 1.18 | 🟢 Normal | -0.010 |  |
| 2026-12-20 06:05:44 | Weraganthota (Mahaweli Ganga) | -1.28 | 🟢 Normal | -0.012 |  |
| 2026-12-20 06:03:00 | Dunamale (Aththanagalu Oya) | 1.18 | 🟢 Normal | -0.020 |  |
| 2026-12-20 07:03:21 | Hanwella (Kelani Ganga) | 1.38 | 🟢 Normal | -0.021 |  |
| 2026-12-20 06:01:04 | Padiyathalawa (Maduru Oya) | 0.93 | 🟢 Normal | -0.030 |  |
| 2026-12-20 06:05:24 | Panadugama (Nilwala Ganga) | 3.82 | 🟢 Normal | -0.033 |  |
| 2026-12-20 07:02:41 | Ellagawa (Kalu Ganga) | 4.74 | 🟢 Normal | -0.036 |  |
| 2026-12-20 06:04:24 | Glencourse (Kelani Ganga) | 9.66 | 🟢 Normal | -0.050 |  |
| 2026-12-20 07:03:10 | Deraniyagala (Kelani Ganga) | 0.51 | 🟢 Normal | -0.058 |  |
| 2026-12-20 07:03:10 | Peradeniya (Mahaweli Ganga) | 2.28 | 🟢 Normal | -0.091 |  |
| 2026-12-20 06:04:07 | Thawalama (Gin Ganga) | 1.60 | 🟢 Normal | -0.128 |  |
| 2026-12-20 06:03:42 | Kalawellawa (Millakanda) (Kalu Ganga) | 2.24 | 🟢 Normal | -0.140 |  |
| 2026-12-20 06:08:10 | Pitabeddara (Nilwala Ganga) | 1.32 | 🟢 Normal | -36.000 |  |

## River Water Level Charts by Station

### Kithulgala (Kelani Ganga)

![Kithulgala](images/stations/kithulgala.png)

### Thaldena (Mahaweli Ganga)

![Thaldena](images/stations/thaldena.png)

### Siyambalanduwa (Heda Oya)

![Siyambalanduwa](images/stations/siyambalanduwa.png)

### Putupaula (Kalu Ganga)

![Putupaula](images/stations/putupaula.png)

### Thanamalwila (Kirindi Oya)

![Thanamalwila](images/stations/thanamalwila.png)

### Katharagama (Menik Ganga)

![Katharagama](images/stations/katharagama.png)

### Baddegama (Gin Ganga)

![Baddegama](images/stations/baddegama.png)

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

### Magura (Kalu Ganga)

![Magura](images/stations/magura.png)

### Norwood (Kelani Ganga)

![Norwood](images/stations/norwood.png)

### Nagalagam Street (Kelani Ganga)

![Nagalagam Street](images/stations/nagalagam-street.png)

### Moraketiya (Walawe Ganga)

![Moraketiya](images/stations/moraketiya.png)

### Badalgama (Maha Oya)

![Badalgama](images/stations/badalgama.png)

### Holombuwa (Kelani Ganga)

![Holombuwa](images/stations/holombuwa.png)

### Manampitiya (Mahaweli Ganga)

![Manampitiya](images/stations/manampitiya.png)

### Thalgahagoda (Nilwala Ganga)

![Thalgahagoda](images/stations/thalgahagoda.png)

### Kuda Oya (Kirindi Oya)

![Kuda Oya](images/stations/kuda-oya.png)

### Thanthirimale (Malwathu Oya)

![Thanthirimale](images/stations/thanthirimale.png)

### Galgamuwa (Mee Oya)

![Galgamuwa](images/stations/galgamuwa.png)

### Rathnapura (Kalu Ganga)

![Rathnapura](images/stations/rathnapura.png)

### Urawa (Nilwala Ganga)

![Urawa](images/stations/urawa.png)

### Weraganthota (Mahaweli Ganga)

![Weraganthota](images/stations/weraganthota.png)

### Dunamale (Aththanagalu Oya)

![Dunamale](images/stations/dunamale.png)

### Hanwella (Kelani Ganga)

![Hanwella](images/stations/hanwella.png)

### Padiyathalawa (Maduru Oya)

![Padiyathalawa](images/stations/padiyathalawa.png)

### Panadugama (Nilwala Ganga)

![Panadugama](images/stations/panadugama.png)

### Ellagawa (Kalu Ganga)

![Ellagawa](images/stations/ellagawa.png)

### Glencourse (Kelani Ganga)

![Glencourse](images/stations/glencourse.png)

### Deraniyagala (Kelani Ganga)

![Deraniyagala](images/stations/deraniyagala.png)

### Peradeniya (Mahaweli Ganga)

![Peradeniya](images/stations/peradeniya.png)

### Thawalama (Gin Ganga)

![Thawalama](images/stations/thawalama.png)

### Kalawellawa (Millakanda) (Kalu Ganga)

![Kalawellawa (Millakanda)](images/stations/kalawellawa-(millakanda).png)

### Pitabeddara (Nilwala Ganga)

![Pitabeddara](images/stations/pitabeddara.png)

![Maintainer](https://img.shields.io/badge/maintainer-nuuuwan-red)
![MadeWith](https://img.shields.io/badge/made_with-python-blue)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)