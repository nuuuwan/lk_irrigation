# lk_irrigation 🇱🇰

![Status: Live](https://img.shields.io/badge/status-live-brightgreen)
![LastUpdated](https://img.shields.io/badge/last_updated-2026--12--24_20:13:55-green)

Realtime Data about *River Water Levels* in Sri Lanka, from the [Irrigation Deptartment](https://www.irrigation.gov.lk)'s [Hydrology and Disaster Management](https://www.irrigation.gov.lk/web/index.php?option=com_content&view=article&id=27&Itemid=128&lang=en) Division.

- [Complete Dataset](data/rwlds) with **351,562 measurements** from **39** stations.
- [Scrape and load logic](src/lk_irrigation/rwld/RiverWaterLevelDataLoadMixin.py)
- [Original Data source](https://www.arcgis.com/apps/dashboards/2cffe83c9ff5497d97375498bdf3ff38)

🇱🇰 River water alerts: No active alerts.
Source: Sri Lanka Irrigation Department https://www.irrigation.gov.lk
Repo: https://github.com/nuuuwan/lk_irrigation
## River Water Level Map

![River Water Level Map](images/map.png)

## Latest measurements

*There were **35** measurements in the last **1 hour**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-24 20:13:55 | Horowpothana (Yan Oya) | 2.22 | 🟢 Normal | 0.000 |  |
| 2026-12-24 20:12:40 | Holombuwa (Kelani Ganga) | 0.50 | 🟢 Normal | 0.000 |  |
| 2026-12-24 20:12:24 | Pitabeddara (Nilwala Ganga) | 1.17 | 🟢 Normal | 0.000 |  |
| 2026-12-24 20:11:27 | Ellagawa (Kalu Ganga) | 4.64 | 🟢 Normal | 0.000 |  |
| 2026-12-24 20:09:34 | Urawa (Nilwala Ganga) | 0.88 | 🟢 Normal | 0.018 | 🔺 Rising |
| 2026-12-24 20:09:34 | Thaldena (Mahaweli Ganga) | 0.74 | 🟢 Normal | -0.009 |  |
| 2026-12-24 20:09:24 | Padiyathalawa (Maduru Oya) | 1.50 | 🟢 Normal | -0.224 |  |
| 2026-12-24 20:08:29 | Putupaula (Kalu Ganga) | 0.37 | 🟢 Normal | -0.100 |  |
| 2026-12-24 20:07:28 | Glencourse (Kelani Ganga) | 9.00 | 🟢 Normal | 0.000 |  |
| 2026-12-24 20:07:17 | Thawalama (Gin Ganga) | 1.69 | 🟢 Normal | 0.072 | 🔺 Rising |
| 2026-12-24 20:06:50 | Giriulla (Maha Oya) | 1.21 | 🟢 Normal | 0.000 |  |
| 2026-12-24 20:05:46 | Nagalagam Street (Kelani Ganga) | 0.18 | 🟢 Normal | -0.028 |  |
| 2026-12-24 20:05:46 | Baddegama (Gin Ganga) | 1.81 | 🟢 Normal | 0.032 | 🔺 Rising |
| 2026-12-24 20:05:30 | Hanwella (Kelani Ganga) | 0.84 | 🟢 Normal | -0.010 |  |
| 2026-12-24 20:04:32 | Badalgama (Maha Oya) | 2.35 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-24 20:04:18 | Dunamale (Aththanagalu Oya) | 0.93 | 🟢 Normal | 0.000 |  |
| 2026-12-24 20:04:02 | Moraketiya (Walawe Ganga) | 1.70 | 🟢 Normal | 0.000 |  |
| 2026-12-24 20:03:58 | Moragaswewa (Deduru Oya) | 0.48 | 🟢 Normal | 0.000 |  |
| 2026-12-24 20:03:53 | Wellawaya (Kirindi Oya) | 1.30 | 🟢 Normal | 0.020 | 🔺 Rising |
| 2026-12-24 20:03:51 | Manampitiya (Mahaweli Ganga) | 2.68 | 🟢 Normal | 0.258 | 🔺 Rising |
| 2026-12-24 20:03:48 | Peradeniya (Mahaweli Ganga) | 2.10 | 🟢 Normal | 0.020 | 🔺 Rising |
| 2026-12-24 20:03:30 | Panadugama (Nilwala Ganga) | 3.50 | 🟢 Normal | 0.049 | 🔺 Rising |
| 2026-12-24 20:03:26 | Magura (Kalu Ganga) | 1.87 | 🟢 Normal | 0.082 | 🔺 Rising |
| 2026-12-24 20:02:56 | Kithulgala (Kelani Ganga) | 1.66 | 🟢 Normal | -0.040 |  |
| 2026-12-24 20:02:47 | Kalawellawa (Millakanda) (Kalu Ganga) | 2.48 | 🟢 Normal | -0.081 |  |
| 2026-12-24 20:02:34 | Norwood (Kelani Ganga) | 0.69 | 🟢 Normal | 0.000 |  |
| 2026-12-24 20:02:17 | Deraniyagala (Kelani Ganga) | 0.42 | 🟢 Normal | -0.020 |  |
| 2026-12-24 20:02:10 | Katharagama (Menik Ganga) | 0.35 | 🟢 Normal | -0.020 |  |
| 2026-12-24 20:02:07 | Siyambalanduwa (Heda Oya) | 0.78 | 🟢 Normal | 0.000 |  |
| 2026-12-24 20:02:02 | Rathnapura (Kalu Ganga) | 1.11 | 🟢 Normal | 0.020 | 🔺 Rising |
| 2026-12-24 20:01:51 | Yaka Wewa (Ma Oya) | 0.56 | 🟢 Normal | 0.000 |  |
| 2026-12-24 20:01:25 | Nawalapitiya (Mahaweli Ganga) | 1.02 | 🟢 Normal | 0.000 |  |
| 2026-12-24 20:01:09 | Thanamalwila (Kirindi Oya) | 1.28 | 🟢 Normal | 0.000 |  |
| 2026-12-24 20:01:00 | Thalgahagoda (Nilwala Ganga) | 0.75 | 🟢 Normal | 0.000 |  |
| 2026-12-24 20:00:30 | Nakkala (Kumbukkan Oya) | 1.29 | 🟢 Normal | 0.010 | 🔺 Rising |

## Latest by Station

*⌛ = Latest measurement is older than **24 hours**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-24 20:03:51 | Manampitiya (Mahaweli Ganga) | 2.68 | 🟢 Normal | 0.258 | 🔺 Rising |
| 2026-12-24 20:03:26 | Magura (Kalu Ganga) | 1.87 | 🟢 Normal | 0.082 | 🔺 Rising |
| 2026-12-24 20:07:17 | Thawalama (Gin Ganga) | 1.69 | 🟢 Normal | 0.072 | 🔺 Rising |
| 2026-12-24 20:03:30 | Panadugama (Nilwala Ganga) | 3.50 | 🟢 Normal | 0.049 | 🔺 Rising |
| 2026-12-24 20:05:46 | Baddegama (Gin Ganga) | 1.81 | 🟢 Normal | 0.032 | 🔺 Rising |
| 2026-12-24 20:03:48 | Peradeniya (Mahaweli Ganga) | 2.10 | 🟢 Normal | 0.020 | 🔺 Rising |
| 2026-12-24 18:02:09 | Thanthirimale (Malwathu Oya) | 1.15 | 🟢 Normal | 0.020 | 🔺 Rising |
| 2026-12-24 20:03:53 | Wellawaya (Kirindi Oya) | 1.30 | 🟢 Normal | 0.020 | 🔺 Rising |
| 2026-12-24 20:02:02 | Rathnapura (Kalu Ganga) | 1.11 | 🟢 Normal | 0.020 | 🔺 Rising |
| 2026-12-24 20:09:34 | Urawa (Nilwala Ganga) | 0.88 | 🟢 Normal | 0.018 | 🔺 Rising |
| 2026-12-24 18:00:14 | Weraganthota (Mahaweli Ganga) | -1.27 | 🟢 Normal | 0.012 | 🔺 Rising |
| 2026-12-24 20:00:30 | Nakkala (Kumbukkan Oya) | 1.29 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-24 20:04:32 | Badalgama (Maha Oya) | 2.35 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-24 18:10:34 | Galgamuwa (Mee Oya) | 0.40 | 🟢 Normal | 0.009 | 🔺 Rising |
| 2026-12-24 20:03:58 | Moragaswewa (Deduru Oya) | 0.48 | 🟢 Normal | 0.000 |  |
| 2026-12-24 20:01:25 | Nawalapitiya (Mahaweli Ganga) | 1.02 | 🟢 Normal | 0.000 |  |
| 2026-12-24 20:01:51 | Yaka Wewa (Ma Oya) | 0.56 | 🟢 Normal | 0.000 |  |
| 2026-12-24 20:06:50 | Giriulla (Maha Oya) | 1.21 | 🟢 Normal | 0.000 |  |
| 2026-12-24 20:13:55 | Horowpothana (Yan Oya) | 2.22 | 🟢 Normal | 0.000 |  |
| 2026-12-24 20:12:24 | Pitabeddara (Nilwala Ganga) | 1.17 | 🟢 Normal | 0.000 |  |
| 2026-12-24 20:02:34 | Norwood (Kelani Ganga) | 0.69 | 🟢 Normal | 0.000 |  |
| 2026-12-24 20:11:27 | Ellagawa (Kalu Ganga) | 4.64 | 🟢 Normal | 0.000 |  |
| 2026-12-24 20:07:28 | Glencourse (Kelani Ganga) | 9.00 | 🟢 Normal | 0.000 |  |
| 2026-12-24 20:04:02 | Moraketiya (Walawe Ganga) | 1.70 | 🟢 Normal | 0.000 |  |
| 2026-12-24 20:02:07 | Siyambalanduwa (Heda Oya) | 0.78 | 🟢 Normal | 0.000 |  |
| 2026-12-24 20:04:18 | Dunamale (Aththanagalu Oya) | 0.93 | 🟢 Normal | 0.000 |  |
| 2026-12-24 20:12:40 | Holombuwa (Kelani Ganga) | 0.50 | 🟢 Normal | 0.000 |  |
| 2026-12-24 20:01:00 | Thalgahagoda (Nilwala Ganga) | 0.75 | 🟢 Normal | 0.000 |  |
| 2026-12-24 19:01:07 | Kuda Oya (Kirindi Oya) | 1.41 | 🟢 Normal | 0.000 |  |
| 2026-12-24 20:01:09 | Thanamalwila (Kirindi Oya) | 1.28 | 🟢 Normal | 0.000 |  |
| 2026-12-24 20:09:34 | Thaldena (Mahaweli Ganga) | 0.74 | 🟢 Normal | -0.009 |  |
| 2026-12-24 20:05:30 | Hanwella (Kelani Ganga) | 0.84 | 🟢 Normal | -0.010 |  |
| 2026-12-24 20:02:10 | Katharagama (Menik Ganga) | 0.35 | 🟢 Normal | -0.020 |  |
| 2026-12-24 20:02:17 | Deraniyagala (Kelani Ganga) | 0.42 | 🟢 Normal | -0.020 |  |
| 2026-12-24 20:05:46 | Nagalagam Street (Kelani Ganga) | 0.18 | 🟢 Normal | -0.028 |  |
| 2026-12-24 20:02:56 | Kithulgala (Kelani Ganga) | 1.66 | 🟢 Normal | -0.040 |  |
| 2026-12-24 20:02:47 | Kalawellawa (Millakanda) (Kalu Ganga) | 2.48 | 🟢 Normal | -0.081 |  |
| 2026-12-24 20:08:29 | Putupaula (Kalu Ganga) | 0.37 | 🟢 Normal | -0.100 |  |
| 2026-12-24 20:09:24 | Padiyathalawa (Maduru Oya) | 1.50 | 🟢 Normal | -0.224 |  |

## River Water Level Charts by Station

### Manampitiya (Mahaweli Ganga)

![Manampitiya](images/stations/manampitiya.png)

### Magura (Kalu Ganga)

![Magura](images/stations/magura.png)

### Thawalama (Gin Ganga)

![Thawalama](images/stations/thawalama.png)

### Panadugama (Nilwala Ganga)

![Panadugama](images/stations/panadugama.png)

### Baddegama (Gin Ganga)

![Baddegama](images/stations/baddegama.png)

### Peradeniya (Mahaweli Ganga)

![Peradeniya](images/stations/peradeniya.png)

### Thanthirimale (Malwathu Oya)

![Thanthirimale](images/stations/thanthirimale.png)

### Wellawaya (Kirindi Oya)

![Wellawaya](images/stations/wellawaya.png)

### Rathnapura (Kalu Ganga)

![Rathnapura](images/stations/rathnapura.png)

### Urawa (Nilwala Ganga)

![Urawa](images/stations/urawa.png)

### Weraganthota (Mahaweli Ganga)

![Weraganthota](images/stations/weraganthota.png)

### Nakkala (Kumbukkan Oya)

![Nakkala](images/stations/nakkala.png)

### Badalgama (Maha Oya)

![Badalgama](images/stations/badalgama.png)

### Galgamuwa (Mee Oya)

![Galgamuwa](images/stations/galgamuwa.png)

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

### Pitabeddara (Nilwala Ganga)

![Pitabeddara](images/stations/pitabeddara.png)

### Norwood (Kelani Ganga)

![Norwood](images/stations/norwood.png)

### Ellagawa (Kalu Ganga)

![Ellagawa](images/stations/ellagawa.png)

### Glencourse (Kelani Ganga)

![Glencourse](images/stations/glencourse.png)

### Moraketiya (Walawe Ganga)

![Moraketiya](images/stations/moraketiya.png)

### Siyambalanduwa (Heda Oya)

![Siyambalanduwa](images/stations/siyambalanduwa.png)

### Dunamale (Aththanagalu Oya)

![Dunamale](images/stations/dunamale.png)

### Holombuwa (Kelani Ganga)

![Holombuwa](images/stations/holombuwa.png)

### Thalgahagoda (Nilwala Ganga)

![Thalgahagoda](images/stations/thalgahagoda.png)

### Kuda Oya (Kirindi Oya)

![Kuda Oya](images/stations/kuda-oya.png)

### Thanamalwila (Kirindi Oya)

![Thanamalwila](images/stations/thanamalwila.png)

### Thaldena (Mahaweli Ganga)

![Thaldena](images/stations/thaldena.png)

### Hanwella (Kelani Ganga)

![Hanwella](images/stations/hanwella.png)

### Katharagama (Menik Ganga)

![Katharagama](images/stations/katharagama.png)

### Deraniyagala (Kelani Ganga)

![Deraniyagala](images/stations/deraniyagala.png)

### Nagalagam Street (Kelani Ganga)

![Nagalagam Street](images/stations/nagalagam-street.png)

### Kithulgala (Kelani Ganga)

![Kithulgala](images/stations/kithulgala.png)

### Kalawellawa (Millakanda) (Kalu Ganga)

![Kalawellawa (Millakanda)](images/stations/kalawellawa-(millakanda).png)

### Putupaula (Kalu Ganga)

![Putupaula](images/stations/putupaula.png)

### Padiyathalawa (Maduru Oya)

![Padiyathalawa](images/stations/padiyathalawa.png)

![Maintainer](https://img.shields.io/badge/maintainer-nuuuwan-red)
![MadeWith](https://img.shields.io/badge/made_with-python-blue)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)