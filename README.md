# lk_irrigation 🇱🇰

![Status: Live](https://img.shields.io/badge/status-live-brightgreen)
![LastUpdated](https://img.shields.io/badge/last_updated-2026--12--16_12:17:44-green)

Realtime Data about *River Water Levels* in Sri Lanka, from the [Irrigation Deptartment](https://www.irrigation.gov.lk)'s [Hydrology and Disaster Management](https://www.irrigation.gov.lk/web/index.php?option=com_content&view=article&id=27&Itemid=128&lang=en) Division.

- [Complete Dataset](data/rwlds) with **344,072 measurements** from **39** stations.
- [Scrape and load logic](src/lk_irrigation/rwld/RiverWaterLevelDataLoadMixin.py)
- [Original Data source](https://www.arcgis.com/apps/dashboards/2cffe83c9ff5497d97375498bdf3ff38)

🇱🇰 River water alerts: No active alerts.
Source: Sri Lanka Irrigation Department https://www.irrigation.gov.lk
Repo: https://github.com/nuuuwan/lk_irrigation
## River Water Level Map

![River Water Level Map](images/map.png)

## Latest measurements

*There were **38** measurements in the last **1 hour**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-16 12:17:44 | Dunamale (Aththanagalu Oya) | 2.38 | 🟢 Normal | -0.016 |  |
| 2026-12-16 12:15:50 | Magura (Kalu Ganga) | 1.71 | 🟢 Normal | -0.068 |  |
| 2026-12-16 12:13:17 | Thalgahagoda (Nilwala Ganga) | 1.10 | 🟢 Normal | 0.000 |  |
| 2026-12-16 12:09:37 | Rathnapura (Kalu Ganga) | 2.00 | 🟢 Normal | -0.063 |  |
| 2026-12-16 12:07:30 | Nagalagam Street (Kelani Ganga) | 0.30 | 🟢 Normal | -0.059 |  |
| 2026-12-16 12:06:43 | Ellagawa (Kalu Ganga) | 6.35 | 🟢 Normal | -0.086 |  |
| 2026-12-16 12:06:15 | Kuda Oya (Kirindi Oya) | 1.57 | 🟢 Normal | -0.009 |  |
| 2026-12-16 12:06:00 | Urawa (Nilwala Ganga) | 1.12 | 🟢 Normal | 0.000 |  |
| 2026-12-16 12:05:22 | Badalgama (Maha Oya) | 3.10 | 🟢 Normal | -0.021 |  |
| 2026-12-16 12:04:52 | Kalawellawa (Millakanda) (Kalu Ganga) | 3.95 | 🟢 Normal | -0.048 |  |
| 2026-12-16 12:04:46 | Holombuwa (Kelani Ganga) | 0.81 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-16 12:04:26 | Pitabeddara (Nilwala Ganga) | 1.10 | 🟢 Normal | -0.010 |  |
| 2026-12-16 12:04:15 | Yaka Wewa (Ma Oya) | 0.57 | 🟢 Normal | 0.000 |  |
| 2026-12-16 12:04:05 | Glencourse (Kelani Ganga) | 10.50 | 🟢 Normal | -0.022 |  |
| 2026-12-16 12:03:36 | Moraketiya (Walawe Ganga) | 1.82 | 🟢 Normal | -0.031 |  |
| 2026-12-16 12:03:33 | Norwood (Kelani Ganga) | 0.84 | 🟢 Normal | 0.000 |  |
| 2026-12-16 12:03:31 | Thanamalwila (Kirindi Oya) | 1.23 | 🟢 Normal | 0.000 |  |
| 2026-12-16 12:03:30 | Panadugama (Nilwala Ganga) | 4.29 | 🟢 Normal | -0.064 |  |
| 2026-12-16 12:03:17 | Padiyathalawa (Maduru Oya) | 1.11 | 🟢 Normal | -0.010 |  |
| 2026-12-16 12:03:04 | Katharagama (Menik Ganga) | 0.28 | 🟢 Normal | 0.000 |  |
| 2026-12-16 12:02:58 | Thawalama (Gin Ganga) | 1.84 | 🟢 Normal | -0.065 |  |
| 2026-12-16 12:02:53 | Giriulla (Maha Oya) | 1.84 | 🟢 Normal | -0.037 |  |
| 2026-12-16 12:02:32 | Kithulgala (Kelani Ganga) | 1.43 | 🟢 Normal | -0.171 |  |
| 2026-12-16 12:02:27 | Deraniyagala (Kelani Ganga) | 0.81 | 🟢 Normal | 0.000 |  |
| 2026-12-16 12:02:24 | Galgamuwa (Mee Oya) | 1.02 | 🟢 Normal | -0.010 |  |
| 2026-12-16 12:02:20 | Putupaula (Kalu Ganga) | 1.22 | 🟢 Normal | -0.072 |  |
| 2026-12-16 12:02:18 | Siyambalanduwa (Heda Oya) | 1.02 | 🟢 Normal | -0.020 |  |
| 2026-12-16 12:02:09 | Hanwella (Kelani Ganga) | 2.64 | 🟢 Normal | -0.070 |  |
| 2026-12-16 12:02:06 | Manampitiya (Mahaweli Ganga) | 2.93 | 🟢 Normal | -0.010 |  |
| 2026-12-16 12:01:57 | Moragaswewa (Deduru Oya) | 2.42 | 🟢 Normal | -0.041 |  |
| 2026-12-16 12:01:56 | Peradeniya (Mahaweli Ganga) | 3.27 | 🟢 Normal | -0.011 |  |
| 2026-12-16 12:01:51 | Wellawaya (Kirindi Oya) | 0.90 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-16 12:01:49 | Thanthirimale (Malwathu Oya) | 2.26 | 🟢 Normal | -0.021 |  |
| 2026-12-16 12:01:46 | Weraganthota (Mahaweli Ganga) | -1.04 | 🟢 Normal | -0.010 |  |
| 2026-12-16 12:01:06 | Thaldena (Mahaweli Ganga) | 0.82 | 🟢 Normal | -0.010 |  |
| 2026-12-16 12:00:46 | Nakkala (Kumbukkan Oya) | 1.36 | 🟢 Normal | 0.000 |  |
| 2026-12-16 12:00:42 | Nawalapitiya (Mahaweli Ganga) | 1.24 | 🟢 Normal | 0.020 | 🔺 Rising |
| 2026-12-16 12:00:05 | Horowpothana (Yan Oya) | 2.30 | 🟢 Normal | -0.021 |  |

## Latest by Station

*⌛ = Latest measurement is older than **24 hours**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-16 12:00:42 | Nawalapitiya (Mahaweli Ganga) | 1.24 | 🟢 Normal | 0.020 | 🔺 Rising |
| 2026-12-16 12:01:51 | Wellawaya (Kirindi Oya) | 0.90 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-16 12:04:46 | Holombuwa (Kelani Ganga) | 0.81 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-16 12:00:46 | Nakkala (Kumbukkan Oya) | 1.36 | 🟢 Normal | 0.000 |  |
| 2026-12-16 12:04:15 | Yaka Wewa (Ma Oya) | 0.57 | 🟢 Normal | 0.000 |  |
| 2026-12-16 12:03:33 | Norwood (Kelani Ganga) | 0.84 | 🟢 Normal | 0.000 |  |
| 2026-12-16 12:02:27 | Deraniyagala (Kelani Ganga) | 0.81 | 🟢 Normal | 0.000 |  |
| 2026-12-16 12:03:04 | Katharagama (Menik Ganga) | 0.28 | 🟢 Normal | 0.000 |  |
| 2026-12-16 12:06:00 | Urawa (Nilwala Ganga) | 1.12 | 🟢 Normal | 0.000 |  |
| 2026-12-16 12:13:17 | Thalgahagoda (Nilwala Ganga) | 1.10 | 🟢 Normal | 0.000 |  |
| 2026-12-16 12:03:31 | Thanamalwila (Kirindi Oya) | 1.23 | 🟢 Normal | 0.000 |  |
| 2026-12-16 12:06:15 | Kuda Oya (Kirindi Oya) | 1.57 | 🟢 Normal | -0.009 |  |
| 2026-12-16 12:03:17 | Padiyathalawa (Maduru Oya) | 1.11 | 🟢 Normal | -0.010 |  |
| 2026-12-16 12:01:06 | Thaldena (Mahaweli Ganga) | 0.82 | 🟢 Normal | -0.010 |  |
| 2026-12-16 12:04:26 | Pitabeddara (Nilwala Ganga) | 1.10 | 🟢 Normal | -0.010 |  |
| 2026-12-16 12:01:46 | Weraganthota (Mahaweli Ganga) | -1.04 | 🟢 Normal | -0.010 |  |
| 2026-12-16 12:02:24 | Galgamuwa (Mee Oya) | 1.02 | 🟢 Normal | -0.010 |  |
| 2026-12-16 12:02:06 | Manampitiya (Mahaweli Ganga) | 2.93 | 🟢 Normal | -0.010 |  |
| 2026-12-16 12:01:56 | Peradeniya (Mahaweli Ganga) | 3.27 | 🟢 Normal | -0.011 |  |
| 2026-12-16 12:17:44 | Dunamale (Aththanagalu Oya) | 2.38 | 🟢 Normal | -0.016 |  |
| 2026-12-16 12:02:18 | Siyambalanduwa (Heda Oya) | 1.02 | 🟢 Normal | -0.020 |  |
| 2026-12-16 12:05:22 | Badalgama (Maha Oya) | 3.10 | 🟢 Normal | -0.021 |  |
| 2026-12-16 12:01:49 | Thanthirimale (Malwathu Oya) | 2.26 | 🟢 Normal | -0.021 |  |
| 2026-12-16 12:00:05 | Horowpothana (Yan Oya) | 2.30 | 🟢 Normal | -0.021 |  |
| 2026-12-16 12:04:05 | Glencourse (Kelani Ganga) | 10.50 | 🟢 Normal | -0.022 |  |
| 2026-12-16 12:03:36 | Moraketiya (Walawe Ganga) | 1.82 | 🟢 Normal | -0.031 |  |
| 2026-12-16 12:02:53 | Giriulla (Maha Oya) | 1.84 | 🟢 Normal | -0.037 |  |
| 2026-12-16 12:01:57 | Moragaswewa (Deduru Oya) | 2.42 | 🟢 Normal | -0.041 |  |
| 2026-12-16 12:04:52 | Kalawellawa (Millakanda) (Kalu Ganga) | 3.95 | 🟢 Normal | -0.048 |  |
| 2026-12-16 12:07:30 | Nagalagam Street (Kelani Ganga) | 0.30 | 🟢 Normal | -0.059 |  |
| 2026-12-16 12:09:37 | Rathnapura (Kalu Ganga) | 2.00 | 🟢 Normal | -0.063 |  |
| 2026-12-16 12:03:30 | Panadugama (Nilwala Ganga) | 4.29 | 🟢 Normal | -0.064 |  |
| 2026-12-16 12:02:58 | Thawalama (Gin Ganga) | 1.84 | 🟢 Normal | -0.065 |  |
| 2026-12-16 12:15:50 | Magura (Kalu Ganga) | 1.71 | 🟢 Normal | -0.068 |  |
| 2026-12-16 12:02:09 | Hanwella (Kelani Ganga) | 2.64 | 🟢 Normal | -0.070 |  |
| 2026-12-16 12:02:20 | Putupaula (Kalu Ganga) | 1.22 | 🟢 Normal | -0.072 |  |
| 2026-12-16 12:06:43 | Ellagawa (Kalu Ganga) | 6.35 | 🟢 Normal | -0.086 |  |
| 2026-12-16 12:02:32 | Kithulgala (Kelani Ganga) | 1.43 | 🟢 Normal | -0.171 |  |
| 2026-12-16 11:27:53 | Baddegama (Gin Ganga) | 2.21 | 🟢 Normal | -2.400 |  |

## River Water Level Charts by Station

### Nawalapitiya (Mahaweli Ganga)

![Nawalapitiya](images/stations/nawalapitiya.png)

### Wellawaya (Kirindi Oya)

![Wellawaya](images/stations/wellawaya.png)

### Holombuwa (Kelani Ganga)

![Holombuwa](images/stations/holombuwa.png)

### Nakkala (Kumbukkan Oya)

![Nakkala](images/stations/nakkala.png)

### Yaka Wewa (Ma Oya)

![Yaka Wewa](images/stations/yaka-wewa.png)

### Norwood (Kelani Ganga)

![Norwood](images/stations/norwood.png)

### Deraniyagala (Kelani Ganga)

![Deraniyagala](images/stations/deraniyagala.png)

### Katharagama (Menik Ganga)

![Katharagama](images/stations/katharagama.png)

### Urawa (Nilwala Ganga)

![Urawa](images/stations/urawa.png)

### Thalgahagoda (Nilwala Ganga)

![Thalgahagoda](images/stations/thalgahagoda.png)

### Thanamalwila (Kirindi Oya)

![Thanamalwila](images/stations/thanamalwila.png)

### Kuda Oya (Kirindi Oya)

![Kuda Oya](images/stations/kuda-oya.png)

### Padiyathalawa (Maduru Oya)

![Padiyathalawa](images/stations/padiyathalawa.png)

### Thaldena (Mahaweli Ganga)

![Thaldena](images/stations/thaldena.png)

### Pitabeddara (Nilwala Ganga)

![Pitabeddara](images/stations/pitabeddara.png)

### Weraganthota (Mahaweli Ganga)

![Weraganthota](images/stations/weraganthota.png)

### Galgamuwa (Mee Oya)

![Galgamuwa](images/stations/galgamuwa.png)

### Manampitiya (Mahaweli Ganga)

![Manampitiya](images/stations/manampitiya.png)

### Peradeniya (Mahaweli Ganga)

![Peradeniya](images/stations/peradeniya.png)

### Dunamale (Aththanagalu Oya)

![Dunamale](images/stations/dunamale.png)

### Siyambalanduwa (Heda Oya)

![Siyambalanduwa](images/stations/siyambalanduwa.png)

### Badalgama (Maha Oya)

![Badalgama](images/stations/badalgama.png)

### Thanthirimale (Malwathu Oya)

![Thanthirimale](images/stations/thanthirimale.png)

### Horowpothana (Yan Oya)

![Horowpothana](images/stations/horowpothana.png)

### Glencourse (Kelani Ganga)

![Glencourse](images/stations/glencourse.png)

### Moraketiya (Walawe Ganga)

![Moraketiya](images/stations/moraketiya.png)

### Giriulla (Maha Oya)

![Giriulla](images/stations/giriulla.png)

### Moragaswewa (Deduru Oya)

![Moragaswewa](images/stations/moragaswewa.png)

### Kalawellawa (Millakanda) (Kalu Ganga)

![Kalawellawa (Millakanda)](images/stations/kalawellawa-(millakanda).png)

### Nagalagam Street (Kelani Ganga)

![Nagalagam Street](images/stations/nagalagam-street.png)

### Rathnapura (Kalu Ganga)

![Rathnapura](images/stations/rathnapura.png)

### Panadugama (Nilwala Ganga)

![Panadugama](images/stations/panadugama.png)

### Thawalama (Gin Ganga)

![Thawalama](images/stations/thawalama.png)

### Magura (Kalu Ganga)

![Magura](images/stations/magura.png)

### Hanwella (Kelani Ganga)

![Hanwella](images/stations/hanwella.png)

### Putupaula (Kalu Ganga)

![Putupaula](images/stations/putupaula.png)

### Ellagawa (Kalu Ganga)

![Ellagawa](images/stations/ellagawa.png)

### Kithulgala (Kelani Ganga)

![Kithulgala](images/stations/kithulgala.png)

### Baddegama (Gin Ganga)

![Baddegama](images/stations/baddegama.png)

![Maintainer](https://img.shields.io/badge/maintainer-nuuuwan-red)
![MadeWith](https://img.shields.io/badge/made_with-python-blue)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)