# lk_irrigation 🇱🇰

![Status: Live](https://img.shields.io/badge/status-live-brightgreen)
![LastUpdated](https://img.shields.io/badge/last_updated-2026--12--03_13:25:11-green)

Realtime Data about *River Water Levels* in Sri Lanka, from the [Irrigation Deptartment](https://www.irrigation.gov.lk)'s [Hydrology and Disaster Management](https://www.irrigation.gov.lk/web/index.php?option=com_content&view=article&id=27&Itemid=128&lang=en) Division.

- [Complete Dataset](data/rwlds) with **332,465 measurements** from **39** stations.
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
| 2026-12-03 13:25:11 | Thalgahagoda (Nilwala Ganga) | 1.38 | 🟢 Normal | 0.022 | 🔺 Rising |
| 2026-12-03 13:21:26 | Thawalama (Gin Ganga) | 1.80 | 🟢 Normal | -0.074 |  |
| 2026-12-03 13:10:50 | Magura (Kalu Ganga) | 2.90 | 🟢 Normal | -0.074 |  |
| 2026-12-03 13:09:23 | Peradeniya (Mahaweli Ganga) | 2.40 | 🟢 Normal | -0.018 |  |
| 2026-12-03 13:06:43 | Yaka Wewa (Ma Oya) | 1.02 | 🟢 Normal | -0.028 |  |
| 2026-12-03 13:06:26 | Horowpothana (Yan Oya) | 4.64 | 🟢 Normal | -0.009 |  |
| 2026-12-03 13:06:00 | Siyambalanduwa (Heda Oya) | 0.68 | 🟢 Normal | 0.000 |  |
| 2026-12-03 13:05:58 | Kithulgala (Kelani Ganga) | 1.78 | 🟢 Normal | 0.306 | 🔺 Rising |
| 2026-12-03 13:05:45 | Badalgama (Maha Oya) | 3.63 | 🟢 Normal | -0.085 |  |
| 2026-12-03 13:05:01 | Weraganthota (Mahaweli Ganga) | -1.79 | 🟢 Normal | 0.056 | 🔺 Rising |
| 2026-12-03 13:04:46 | Thanamalwila (Kirindi Oya) | 1.47 | 🟢 Normal | -0.020 |  |
| 2026-12-03 13:04:43 | Urawa (Nilwala Ganga) | 1.00 | 🟢 Normal | 0.000 |  |
| 2026-12-03 13:04:37 | Manampitiya (Mahaweli Ganga) | 2.04 | 🟢 Normal | -0.029 |  |
| 2026-12-03 13:04:15 | Ellagawa (Kalu Ganga) | 5.84 | 🟢 Normal | -0.062 |  |
| 2026-12-03 13:03:56 | Moraketiya (Walawe Ganga) | 1.70 | 🟢 Normal | -0.010 |  |
| 2026-12-03 13:03:56 | Katharagama (Menik Ganga) | 0.32 | 🟢 Normal | 0.000 |  |
| 2026-12-03 13:03:31 | Kalawellawa (Millakanda) (Kalu Ganga) | 4.78 | 🟢 Normal | -0.068 |  |
| 2026-12-03 13:03:28 | Baddegama (Gin Ganga) | 2.59 | 🟢 Normal | -0.030 |  |
| 2026-12-03 13:03:23 | Norwood (Kelani Ganga) | 0.84 | 🟢 Normal | -0.010 |  |
| 2026-12-03 13:03:06 | Deraniyagala (Kelani Ganga) | 0.61 | 🟢 Normal | 0.000 |  |
| 2026-12-03 13:02:48 | Holombuwa (Kelani Ganga) | 0.85 | 🟢 Normal | -0.022 |  |
| 2026-12-03 13:02:36 | Moragaswewa (Deduru Oya) | 0.45 | 🟢 Normal | 0.000 |  |
| 2026-12-03 13:02:35 | Hanwella (Kelani Ganga) | 2.75 | 🟢 Normal | -0.100 |  |
| 2026-12-03 13:02:33 | Rathnapura (Kalu Ganga) | 1.92 | 🟢 Normal | -0.039 |  |
| 2026-12-03 13:02:30 | Putupaula (Kalu Ganga) | 1.18 | 🟢 Normal | -0.029 |  |
| 2026-12-03 13:02:25 | Panadugama (Nilwala Ganga) | 4.98 | 🟢 Normal | -0.033 |  |
| 2026-12-03 13:02:18 | Dunamale (Aththanagalu Oya) | 3.29 | 🟢 Normal | -0.069 |  |
| 2026-12-03 13:02:15 | Giriulla (Maha Oya) | 2.38 | 🟢 Normal | -0.049 |  |
| 2026-12-03 13:02:10 | Galgamuwa (Mee Oya) | 0.40 | 🟢 Normal | 0.000 |  |
| 2026-12-03 13:02:03 | Kuda Oya (Kirindi Oya) | 1.68 | 🟢 Normal | -0.010 |  |
| 2026-12-03 13:02:02 | Thaldena (Mahaweli Ganga) | 0.46 | 🟢 Normal | -0.010 |  |
| 2026-12-03 13:01:38 | Nawalapitiya (Mahaweli Ganga) | 1.21 | 🟢 Normal | -0.010 |  |
| 2026-12-03 13:01:29 | Wellawaya (Kirindi Oya) | 1.30 | 🟢 Normal | -0.031 |  |
| 2026-12-03 13:01:17 | Glencourse (Kelani Ganga) | 10.32 | 🟢 Normal | -0.032 |  |
| 2026-12-03 13:01:10 | Pitabeddara (Nilwala Ganga) | 1.54 | 🟢 Normal | -0.031 |  |
| 2026-12-03 13:01:10 | Nagalagam Street (Kelani Ganga) | 0.52 | 🟢 Normal | -0.062 |  |
| 2026-12-03 13:01:05 | Nakkala (Kumbukkan Oya) | 0.89 | 🟢 Normal | 0.000 |  |
| 2026-12-03 13:00:36 | Padiyathalawa (Maduru Oya) | 1.10 | 🟢 Normal | 0.032 | 🔺 Rising |

## Latest by Station

*⌛ = Latest measurement is older than **24 hours**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-03 13:05:58 | Kithulgala (Kelani Ganga) | 1.78 | 🟢 Normal | 0.306 | 🔺 Rising |
| 2026-12-03 13:05:01 | Weraganthota (Mahaweli Ganga) | -1.79 | 🟢 Normal | 0.056 | 🔺 Rising |
| 2026-12-03 13:00:36 | Padiyathalawa (Maduru Oya) | 1.10 | 🟢 Normal | 0.032 | 🔺 Rising |
| 2026-12-03 13:25:11 | Thalgahagoda (Nilwala Ganga) | 1.38 | 🟢 Normal | 0.022 | 🔺 Rising |
| 2026-12-03 13:01:05 | Nakkala (Kumbukkan Oya) | 0.89 | 🟢 Normal | 0.000 |  |
| 2026-12-03 13:02:36 | Moragaswewa (Deduru Oya) | 0.45 | 🟢 Normal | 0.000 |  |
| 2026-12-03 13:02:10 | Galgamuwa (Mee Oya) | 0.40 | 🟢 Normal | 0.000 |  |
| 2026-12-03 13:03:06 | Deraniyagala (Kelani Ganga) | 0.61 | 🟢 Normal | 0.000 |  |
| 2026-12-03 13:06:00 | Siyambalanduwa (Heda Oya) | 0.68 | 🟢 Normal | 0.000 |  |
| 2026-12-03 13:03:56 | Katharagama (Menik Ganga) | 0.32 | 🟢 Normal | 0.000 |  |
| 2026-12-03 13:04:43 | Urawa (Nilwala Ganga) | 1.00 | 🟢 Normal | 0.000 |  |
| 2026-12-03 13:06:26 | Horowpothana (Yan Oya) | 4.64 | 🟢 Normal | -0.009 |  |
| 2026-12-03 13:03:56 | Moraketiya (Walawe Ganga) | 1.70 | 🟢 Normal | -0.010 |  |
| 2026-12-03 13:03:23 | Norwood (Kelani Ganga) | 0.84 | 🟢 Normal | -0.010 |  |
| 2026-12-03 13:02:03 | Kuda Oya (Kirindi Oya) | 1.68 | 🟢 Normal | -0.010 |  |
| 2026-12-03 13:02:02 | Thaldena (Mahaweli Ganga) | 0.46 | 🟢 Normal | -0.010 |  |
| 2026-12-03 13:01:38 | Nawalapitiya (Mahaweli Ganga) | 1.21 | 🟢 Normal | -0.010 |  |
| 2026-12-03 13:09:23 | Peradeniya (Mahaweli Ganga) | 2.40 | 🟢 Normal | -0.018 |  |
| 2026-12-03 12:06:27 | Thanthirimale (Malwathu Oya) | 2.38 | 🟢 Normal | -0.018 |  |
| 2026-12-03 13:04:46 | Thanamalwila (Kirindi Oya) | 1.47 | 🟢 Normal | -0.020 |  |
| 2026-12-03 13:02:48 | Holombuwa (Kelani Ganga) | 0.85 | 🟢 Normal | -0.022 |  |
| 2026-12-03 13:06:43 | Yaka Wewa (Ma Oya) | 1.02 | 🟢 Normal | -0.028 |  |
| 2026-12-03 13:02:30 | Putupaula (Kalu Ganga) | 1.18 | 🟢 Normal | -0.029 |  |
| 2026-12-03 13:04:37 | Manampitiya (Mahaweli Ganga) | 2.04 | 🟢 Normal | -0.029 |  |
| 2026-12-03 13:03:28 | Baddegama (Gin Ganga) | 2.59 | 🟢 Normal | -0.030 |  |
| 2026-12-03 13:01:29 | Wellawaya (Kirindi Oya) | 1.30 | 🟢 Normal | -0.031 |  |
| 2026-12-03 13:01:10 | Pitabeddara (Nilwala Ganga) | 1.54 | 🟢 Normal | -0.031 |  |
| 2026-12-03 13:01:17 | Glencourse (Kelani Ganga) | 10.32 | 🟢 Normal | -0.032 |  |
| 2026-12-03 13:02:25 | Panadugama (Nilwala Ganga) | 4.98 | 🟢 Normal | -0.033 |  |
| 2026-12-03 13:02:33 | Rathnapura (Kalu Ganga) | 1.92 | 🟢 Normal | -0.039 |  |
| 2026-12-03 13:02:15 | Giriulla (Maha Oya) | 2.38 | 🟢 Normal | -0.049 |  |
| 2026-12-03 13:04:15 | Ellagawa (Kalu Ganga) | 5.84 | 🟢 Normal | -0.062 |  |
| 2026-12-03 13:01:10 | Nagalagam Street (Kelani Ganga) | 0.52 | 🟢 Normal | -0.062 |  |
| 2026-12-03 13:03:31 | Kalawellawa (Millakanda) (Kalu Ganga) | 4.78 | 🟢 Normal | -0.068 |  |
| 2026-12-03 13:02:18 | Dunamale (Aththanagalu Oya) | 3.29 | 🟢 Normal | -0.069 |  |
| 2026-12-03 13:21:26 | Thawalama (Gin Ganga) | 1.80 | 🟢 Normal | -0.074 |  |
| 2026-12-03 13:10:50 | Magura (Kalu Ganga) | 2.90 | 🟢 Normal | -0.074 |  |
| 2026-12-03 13:05:45 | Badalgama (Maha Oya) | 3.63 | 🟢 Normal | -0.085 |  |
| 2026-12-03 13:02:35 | Hanwella (Kelani Ganga) | 2.75 | 🟢 Normal | -0.100 |  |

## River Water Level Charts by Station

### Kithulgala (Kelani Ganga)

![Kithulgala](images/stations/kithulgala.png)

### Weraganthota (Mahaweli Ganga)

![Weraganthota](images/stations/weraganthota.png)

### Padiyathalawa (Maduru Oya)

![Padiyathalawa](images/stations/padiyathalawa.png)

### Thalgahagoda (Nilwala Ganga)

![Thalgahagoda](images/stations/thalgahagoda.png)

### Nakkala (Kumbukkan Oya)

![Nakkala](images/stations/nakkala.png)

### Moragaswewa (Deduru Oya)

![Moragaswewa](images/stations/moragaswewa.png)

### Galgamuwa (Mee Oya)

![Galgamuwa](images/stations/galgamuwa.png)

### Deraniyagala (Kelani Ganga)

![Deraniyagala](images/stations/deraniyagala.png)

### Siyambalanduwa (Heda Oya)

![Siyambalanduwa](images/stations/siyambalanduwa.png)

### Katharagama (Menik Ganga)

![Katharagama](images/stations/katharagama.png)

### Urawa (Nilwala Ganga)

![Urawa](images/stations/urawa.png)

### Horowpothana (Yan Oya)

![Horowpothana](images/stations/horowpothana.png)

### Moraketiya (Walawe Ganga)

![Moraketiya](images/stations/moraketiya.png)

### Norwood (Kelani Ganga)

![Norwood](images/stations/norwood.png)

### Kuda Oya (Kirindi Oya)

![Kuda Oya](images/stations/kuda-oya.png)

### Thaldena (Mahaweli Ganga)

![Thaldena](images/stations/thaldena.png)

### Nawalapitiya (Mahaweli Ganga)

![Nawalapitiya](images/stations/nawalapitiya.png)

### Peradeniya (Mahaweli Ganga)

![Peradeniya](images/stations/peradeniya.png)

### Thanthirimale (Malwathu Oya)

![Thanthirimale](images/stations/thanthirimale.png)

### Thanamalwila (Kirindi Oya)

![Thanamalwila](images/stations/thanamalwila.png)

### Holombuwa (Kelani Ganga)

![Holombuwa](images/stations/holombuwa.png)

### Yaka Wewa (Ma Oya)

![Yaka Wewa](images/stations/yaka-wewa.png)

### Putupaula (Kalu Ganga)

![Putupaula](images/stations/putupaula.png)

### Manampitiya (Mahaweli Ganga)

![Manampitiya](images/stations/manampitiya.png)

### Baddegama (Gin Ganga)

![Baddegama](images/stations/baddegama.png)

### Wellawaya (Kirindi Oya)

![Wellawaya](images/stations/wellawaya.png)

### Pitabeddara (Nilwala Ganga)

![Pitabeddara](images/stations/pitabeddara.png)

### Glencourse (Kelani Ganga)

![Glencourse](images/stations/glencourse.png)

### Panadugama (Nilwala Ganga)

![Panadugama](images/stations/panadugama.png)

### Rathnapura (Kalu Ganga)

![Rathnapura](images/stations/rathnapura.png)

### Giriulla (Maha Oya)

![Giriulla](images/stations/giriulla.png)

### Ellagawa (Kalu Ganga)

![Ellagawa](images/stations/ellagawa.png)

### Nagalagam Street (Kelani Ganga)

![Nagalagam Street](images/stations/nagalagam-street.png)

### Kalawellawa (Millakanda) (Kalu Ganga)

![Kalawellawa (Millakanda)](images/stations/kalawellawa-(millakanda).png)

### Dunamale (Aththanagalu Oya)

![Dunamale](images/stations/dunamale.png)

### Thawalama (Gin Ganga)

![Thawalama](images/stations/thawalama.png)

### Magura (Kalu Ganga)

![Magura](images/stations/magura.png)

### Badalgama (Maha Oya)

![Badalgama](images/stations/badalgama.png)

### Hanwella (Kelani Ganga)

![Hanwella](images/stations/hanwella.png)

![Maintainer](https://img.shields.io/badge/maintainer-nuuuwan-red)
![MadeWith](https://img.shields.io/badge/made_with-python-blue)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)