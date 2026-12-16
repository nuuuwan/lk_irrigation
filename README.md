# lk_irrigation 🇱🇰

![Status: Live](https://img.shields.io/badge/status-live-brightgreen)
![LastUpdated](https://img.shields.io/badge/last_updated-2026--12--16_13:03:18-green)

Realtime Data about *River Water Levels* in Sri Lanka, from the [Irrigation Deptartment](https://www.irrigation.gov.lk)'s [Hydrology and Disaster Management](https://www.irrigation.gov.lk/web/index.php?option=com_content&view=article&id=27&Itemid=128&lang=en) Division.

- [Complete Dataset](data/rwlds) with **344,093 measurements** from **39** stations.
- [Scrape and load logic](src/lk_irrigation/rwld/RiverWaterLevelDataLoadMixin.py)
- [Original Data source](https://www.arcgis.com/apps/dashboards/2cffe83c9ff5497d97375498bdf3ff38)

🇱🇰 River water alerts: No active alerts.
Source: Sri Lanka Irrigation Department https://www.irrigation.gov.lk
Repo: https://github.com/nuuuwan/lk_irrigation
## River Water Level Map

![River Water Level Map](images/map.png)

## Latest measurements

*There were **21** measurements in the last **1 hour**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-16 13:03:18 | Norwood (Kelani Ganga) | 0.83 | 🟢 Normal | -0.010 |  |
| 2026-12-16 13:03:17 | Wellawaya (Kirindi Oya) | 0.90 | 🟢 Normal | 0.000 |  |
| 2026-12-16 13:03:11 | Thaldena (Mahaweli Ganga) | 0.82 | 🟢 Normal | 0.000 |  |
| 2026-12-16 13:03:06 | Ellagawa (Kalu Ganga) | 6.30 | 🟢 Normal | -0.053 |  |
| 2026-12-16 13:02:51 | Kalawellawa (Millakanda) (Kalu Ganga) | 3.87 | 🟢 Normal | -0.083 |  |
| 2026-12-16 13:02:50 | Thanthirimale (Malwathu Oya) | 2.25 | 🟢 Normal | -0.010 |  |
| 2026-12-16 13:02:37 | Pitabeddara (Nilwala Ganga) | 1.09 | 🟢 Normal | -0.010 |  |
| 2026-12-16 13:02:37 | Hanwella (Kelani Ganga) | 2.57 | 🟢 Normal | -0.069 |  |
| 2026-12-16 13:02:37 | Moragaswewa (Deduru Oya) | 2.39 | 🟢 Normal | -0.030 |  |
| 2026-12-16 13:02:13 | Deraniyagala (Kelani Ganga) | 0.81 | 🟢 Normal | 0.000 |  |
| 2026-12-16 13:02:10 | Thanamalwila (Kirindi Oya) | 1.23 | 🟢 Normal | 0.000 |  |
| 2026-12-16 13:02:04 | Yaka Wewa (Ma Oya) | 0.57 | 🟢 Normal | 0.000 |  |
| 2026-12-16 13:01:51 | Putupaula (Kalu Ganga) | 1.17 | 🟢 Normal | -0.050 |  |
| 2026-12-16 13:01:42 | Padiyathalawa (Maduru Oya) | 1.11 | 🟢 Normal | 0.000 |  |
| 2026-12-16 13:01:36 | Magura (Kalu Ganga) | 1.69 | 🟢 Normal | -0.026 |  |
| 2026-12-16 13:01:32 | Kithulgala (Kelani Ganga) | 1.69 | 🟢 Normal | 0.264 | 🔺 Rising |
| 2026-12-16 13:01:23 | Nawalapitiya (Mahaweli Ganga) | 1.21 | 🟢 Normal | -0.030 |  |
| 2026-12-16 13:01:00 | Manampitiya (Mahaweli Ganga) | 2.93 | 🟢 Normal | 0.000 |  |
| 2026-12-16 13:00:34 | Weraganthota (Mahaweli Ganga) | -1.04 | 🟢 Normal | 0.000 |  |
| 2026-12-16 13:00:25 | Nakkala (Kumbukkan Oya) | 1.36 | 🟢 Normal | 0.000 |  |
| 2026-12-16 13:00:18 | Siyambalanduwa (Heda Oya) | 1.01 | 🟢 Normal | -0.010 |  |

## Latest by Station

*⌛ = Latest measurement is older than **24 hours**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-16 13:01:32 | Kithulgala (Kelani Ganga) | 1.69 | 🟢 Normal | 0.264 | 🔺 Rising |
| 2026-12-16 12:04:46 | Holombuwa (Kelani Ganga) | 0.81 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-16 13:00:34 | Weraganthota (Mahaweli Ganga) | -1.04 | 🟢 Normal | 0.000 |  |
| 2026-12-16 13:03:17 | Wellawaya (Kirindi Oya) | 0.90 | 🟢 Normal | 0.000 |  |
| 2026-12-16 13:00:25 | Nakkala (Kumbukkan Oya) | 1.36 | 🟢 Normal | 0.000 |  |
| 2026-12-16 13:02:04 | Yaka Wewa (Ma Oya) | 0.57 | 🟢 Normal | 0.000 |  |
| 2026-12-16 13:02:13 | Deraniyagala (Kelani Ganga) | 0.81 | 🟢 Normal | 0.000 |  |
| 2026-12-16 13:01:42 | Padiyathalawa (Maduru Oya) | 1.11 | 🟢 Normal | 0.000 |  |
| 2026-12-16 13:03:11 | Thaldena (Mahaweli Ganga) | 0.82 | 🟢 Normal | 0.000 |  |
| 2026-12-16 12:03:04 | Katharagama (Menik Ganga) | 0.28 | 🟢 Normal | 0.000 |  |
| 2026-12-16 13:01:00 | Manampitiya (Mahaweli Ganga) | 2.93 | 🟢 Normal | 0.000 |  |
| 2026-12-16 12:06:00 | Urawa (Nilwala Ganga) | 1.12 | 🟢 Normal | 0.000 |  |
| 2026-12-16 12:13:17 | Thalgahagoda (Nilwala Ganga) | 1.10 | 🟢 Normal | 0.000 |  |
| 2026-12-16 13:02:10 | Thanamalwila (Kirindi Oya) | 1.23 | 🟢 Normal | 0.000 |  |
| 2026-12-16 12:06:15 | Kuda Oya (Kirindi Oya) | 1.57 | 🟢 Normal | -0.009 |  |
| 2026-12-16 13:02:50 | Thanthirimale (Malwathu Oya) | 2.25 | 🟢 Normal | -0.010 |  |
| 2026-12-16 13:03:18 | Norwood (Kelani Ganga) | 0.83 | 🟢 Normal | -0.010 |  |
| 2026-12-16 12:02:24 | Galgamuwa (Mee Oya) | 1.02 | 🟢 Normal | -0.010 |  |
| 2026-12-16 13:02:37 | Pitabeddara (Nilwala Ganga) | 1.09 | 🟢 Normal | -0.010 |  |
| 2026-12-16 13:00:18 | Siyambalanduwa (Heda Oya) | 1.01 | 🟢 Normal | -0.010 |  |
| 2026-12-16 12:01:56 | Peradeniya (Mahaweli Ganga) | 3.27 | 🟢 Normal | -0.011 |  |
| 2026-12-16 12:17:44 | Dunamale (Aththanagalu Oya) | 2.38 | 🟢 Normal | -0.016 |  |
| 2026-12-16 12:05:22 | Badalgama (Maha Oya) | 3.10 | 🟢 Normal | -0.021 |  |
| 2026-12-16 12:00:05 | Horowpothana (Yan Oya) | 2.30 | 🟢 Normal | -0.021 |  |
| 2026-12-16 12:04:05 | Glencourse (Kelani Ganga) | 10.50 | 🟢 Normal | -0.022 |  |
| 2026-12-16 13:01:36 | Magura (Kalu Ganga) | 1.69 | 🟢 Normal | -0.026 |  |
| 2026-12-16 13:01:23 | Nawalapitiya (Mahaweli Ganga) | 1.21 | 🟢 Normal | -0.030 |  |
| 2026-12-16 13:02:37 | Moragaswewa (Deduru Oya) | 2.39 | 🟢 Normal | -0.030 |  |
| 2026-12-16 12:03:36 | Moraketiya (Walawe Ganga) | 1.82 | 🟢 Normal | -0.031 |  |
| 2026-12-16 12:02:53 | Giriulla (Maha Oya) | 1.84 | 🟢 Normal | -0.037 |  |
| 2026-12-16 13:01:51 | Putupaula (Kalu Ganga) | 1.17 | 🟢 Normal | -0.050 |  |
| 2026-12-16 13:03:06 | Ellagawa (Kalu Ganga) | 6.30 | 🟢 Normal | -0.053 |  |
| 2026-12-16 12:07:30 | Nagalagam Street (Kelani Ganga) | 0.30 | 🟢 Normal | -0.059 |  |
| 2026-12-16 12:09:37 | Rathnapura (Kalu Ganga) | 2.00 | 🟢 Normal | -0.063 |  |
| 2026-12-16 12:03:30 | Panadugama (Nilwala Ganga) | 4.29 | 🟢 Normal | -0.064 |  |
| 2026-12-16 12:02:58 | Thawalama (Gin Ganga) | 1.84 | 🟢 Normal | -0.065 |  |
| 2026-12-16 13:02:37 | Hanwella (Kelani Ganga) | 2.57 | 🟢 Normal | -0.069 |  |
| 2026-12-16 13:02:51 | Kalawellawa (Millakanda) (Kalu Ganga) | 3.87 | 🟢 Normal | -0.083 |  |
| 2026-12-16 11:27:53 | Baddegama (Gin Ganga) | 2.21 | 🟢 Normal | -2.400 |  |

## River Water Level Charts by Station

### Kithulgala (Kelani Ganga)

![Kithulgala](images/stations/kithulgala.png)

### Holombuwa (Kelani Ganga)

![Holombuwa](images/stations/holombuwa.png)

### Weraganthota (Mahaweli Ganga)

![Weraganthota](images/stations/weraganthota.png)

### Wellawaya (Kirindi Oya)

![Wellawaya](images/stations/wellawaya.png)

### Nakkala (Kumbukkan Oya)

![Nakkala](images/stations/nakkala.png)

### Yaka Wewa (Ma Oya)

![Yaka Wewa](images/stations/yaka-wewa.png)

### Deraniyagala (Kelani Ganga)

![Deraniyagala](images/stations/deraniyagala.png)

### Padiyathalawa (Maduru Oya)

![Padiyathalawa](images/stations/padiyathalawa.png)

### Thaldena (Mahaweli Ganga)

![Thaldena](images/stations/thaldena.png)

### Katharagama (Menik Ganga)

![Katharagama](images/stations/katharagama.png)

### Manampitiya (Mahaweli Ganga)

![Manampitiya](images/stations/manampitiya.png)

### Urawa (Nilwala Ganga)

![Urawa](images/stations/urawa.png)

### Thalgahagoda (Nilwala Ganga)

![Thalgahagoda](images/stations/thalgahagoda.png)

### Thanamalwila (Kirindi Oya)

![Thanamalwila](images/stations/thanamalwila.png)

### Kuda Oya (Kirindi Oya)

![Kuda Oya](images/stations/kuda-oya.png)

### Thanthirimale (Malwathu Oya)

![Thanthirimale](images/stations/thanthirimale.png)

### Norwood (Kelani Ganga)

![Norwood](images/stations/norwood.png)

### Galgamuwa (Mee Oya)

![Galgamuwa](images/stations/galgamuwa.png)

### Pitabeddara (Nilwala Ganga)

![Pitabeddara](images/stations/pitabeddara.png)

### Siyambalanduwa (Heda Oya)

![Siyambalanduwa](images/stations/siyambalanduwa.png)

### Peradeniya (Mahaweli Ganga)

![Peradeniya](images/stations/peradeniya.png)

### Dunamale (Aththanagalu Oya)

![Dunamale](images/stations/dunamale.png)

### Badalgama (Maha Oya)

![Badalgama](images/stations/badalgama.png)

### Horowpothana (Yan Oya)

![Horowpothana](images/stations/horowpothana.png)

### Glencourse (Kelani Ganga)

![Glencourse](images/stations/glencourse.png)

### Magura (Kalu Ganga)

![Magura](images/stations/magura.png)

### Nawalapitiya (Mahaweli Ganga)

![Nawalapitiya](images/stations/nawalapitiya.png)

### Moragaswewa (Deduru Oya)

![Moragaswewa](images/stations/moragaswewa.png)

### Moraketiya (Walawe Ganga)

![Moraketiya](images/stations/moraketiya.png)

### Giriulla (Maha Oya)

![Giriulla](images/stations/giriulla.png)

### Putupaula (Kalu Ganga)

![Putupaula](images/stations/putupaula.png)

### Ellagawa (Kalu Ganga)

![Ellagawa](images/stations/ellagawa.png)

### Nagalagam Street (Kelani Ganga)

![Nagalagam Street](images/stations/nagalagam-street.png)

### Rathnapura (Kalu Ganga)

![Rathnapura](images/stations/rathnapura.png)

### Panadugama (Nilwala Ganga)

![Panadugama](images/stations/panadugama.png)

### Thawalama (Gin Ganga)

![Thawalama](images/stations/thawalama.png)

### Hanwella (Kelani Ganga)

![Hanwella](images/stations/hanwella.png)

### Kalawellawa (Millakanda) (Kalu Ganga)

![Kalawellawa (Millakanda)](images/stations/kalawellawa-(millakanda).png)

### Baddegama (Gin Ganga)

![Baddegama](images/stations/baddegama.png)

![Maintainer](https://img.shields.io/badge/maintainer-nuuuwan-red)
![MadeWith](https://img.shields.io/badge/made_with-python-blue)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)