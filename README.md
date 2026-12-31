# lk_irrigation 🇱🇰

![Status: Live](https://img.shields.io/badge/status-live-brightgreen)
![LastUpdated](https://img.shields.io/badge/last_updated-2026--12--31_12:11:16-green)

Realtime Data about *River Water Levels* in Sri Lanka, from the [Irrigation Deptartment](https://www.irrigation.gov.lk)'s [Hydrology and Disaster Management](https://www.irrigation.gov.lk/web/index.php?option=com_content&view=article&id=27&Itemid=128&lang=en) Division.

- [Complete Dataset](data/rwlds) with **357,508 measurements** from **39** stations.
- [Scrape and load logic](src/lk_irrigation/rwld/RiverWaterLevelDataLoadMixin.py)
- [Original Data source](https://www.arcgis.com/apps/dashboards/2cffe83c9ff5497d97375498bdf3ff38)

🇱🇰 River water alerts: No active alerts.
Source: Sri Lanka Irrigation Department https://www.irrigation.gov.lk
Repo: https://github.com/nuuuwan/lk_irrigation
## River Water Level Map

![River Water Level Map](images/map.png)

## Latest measurements

*There were **40** measurements in the last **1 hour**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-31 12:11:16 | Thalgahagoda (Nilwala Ganga) | 0.46 | 🟢 Normal | -0.069 |  |
| 2026-12-31 12:07:38 | Rathnapura (Kalu Ganga) | 1.61 | 🟢 Normal | -0.037 |  |
| 2026-12-31 12:07:36 | Putupaula (Kalu Ganga) | 0.58 | 🟢 Normal | -0.078 |  |
| 2026-12-31 12:06:38 | Katharagama (Menik Ganga) | 0.41 | 🟢 Normal | -0.009 |  |
| 2026-12-31 12:06:08 | Wellawaya (Kirindi Oya) | 1.41 | 🟢 Normal | 0.000 |  |
| 2026-12-31 12:05:50 | Norwood (Kelani Ganga) | 0.76 | 🟢 Normal | -0.010 |  |
| 2026-12-31 12:05:38 | Galgamuwa (Mee Oya) | 0.36 | 🟢 Normal | 0.000 |  |
| 2026-12-31 12:05:33 | Padiyathalawa (Maduru Oya) | 1.43 | 🟢 Normal | -0.010 |  |
| 2026-12-31 12:05:15 | Holombuwa (Kelani Ganga) | 0.46 | 🟢 Normal | 0.000 |  |
| 2026-12-31 12:05:10 | Deraniyagala (Kelani Ganga) | 0.47 | 🟢 Normal | 0.040 | 🔺 Rising |
| 2026-12-31 12:05:08 | Baddegama (Gin Ganga) | 2.18 | 🟢 Normal | 0.000 |  |
| 2026-12-31 12:04:50 | Urawa (Nilwala Ganga) | 0.59 | 🟢 Normal | 0.000 |  |
| 2026-12-31 12:04:48 | Glencourse (Kelani Ganga) | 9.00 | 🟢 Normal | 0.000 |  |
| 2026-12-31 12:04:31 | Thawalama (Gin Ganga) | 1.64 | 🟢 Normal | -0.031 |  |
| 2026-12-31 12:04:18 | Nagalagam Street (Kelani Ganga) | 0.15 | 🟢 Normal | -0.062 |  |
| 2026-12-31 12:04:17 | Kalawellawa (Millakanda) (Kalu Ganga) | 2.95 | 🟢 Normal | -0.050 |  |
| 2026-12-31 12:04:12 | Moragaswewa (Deduru Oya) | 0.96 | 🟢 Normal | -0.011 |  |
| 2026-12-31 12:04:10 | Manampitiya (Mahaweli Ganga) | 2.88 | 🟢 Normal | -0.048 |  |
| 2026-12-31 12:04:06 | Panadugama (Nilwala Ganga) | 3.23 | 🟢 Normal | -0.020 |  |
| 2026-12-31 12:03:54 | Horowpothana (Yan Oya) | 2.72 | 🟢 Normal | -0.193 |  |
| 2026-12-31 12:03:27 | Nawalapitiya (Mahaweli Ganga) | 1.01 | 🟢 Normal | -0.010 |  |
| 2026-12-31 12:03:23 | Ellagawa (Kalu Ganga) | 5.33 | 🟢 Normal | -0.050 |  |
| 2026-12-31 12:03:12 | Thanamalwila (Kirindi Oya) | 1.62 | 🟢 Normal | -0.010 |  |
| 2026-12-31 12:02:55 | Nakkala (Kumbukkan Oya) | 1.58 | 🟢 Normal | -0.010 |  |
| 2026-12-31 12:02:46 | Kithulgala (Kelani Ganga) | 1.45 | 🟢 Normal | 0.020 | 🔺 Rising |
| 2026-12-31 12:02:42 | Giriulla (Maha Oya) | 1.15 | 🟢 Normal | 0.000 |  |
| 2026-12-31 12:02:34 | Hanwella (Kelani Ganga) | 1.00 | 🟢 Normal | -0.040 |  |
| 2026-12-31 12:02:24 | Badalgama (Maha Oya) | 2.31 | 🟢 Normal | -0.010 |  |
| 2026-12-31 12:02:19 | Thaldena (Mahaweli Ganga) | 1.13 | 🟢 Normal | -0.021 |  |
| 2026-12-31 12:02:17 | Baddegama (Gin Ganga) | 2.18 | 🟢 Normal | 0.000 |  |
| 2026-12-31 12:02:15 | Siyambalanduwa (Heda Oya) | 1.50 | 🟢 Normal | -0.019 |  |
| 2026-12-31 12:02:09 | Kuda Oya (Kirindi Oya) | 1.64 | 🟢 Normal | 0.000 |  |
| 2026-12-31 12:02:04 | Yaka Wewa (Ma Oya) | 0.60 | 🟢 Normal | 0.000 |  |
| 2026-12-31 12:01:40 | Pitabeddara (Nilwala Ganga) | 1.12 | 🟢 Normal | 0.000 |  |
| 2026-12-31 12:01:35 | Peradeniya (Mahaweli Ganga) | 1.80 | 🟢 Normal | -0.054 |  |
| 2026-12-31 12:01:27 | Dunamale (Aththanagalu Oya) | 0.98 | 🟢 Normal | 0.000 |  |
| 2026-12-31 12:01:15 | Weraganthota (Mahaweli Ganga) | -0.51 | 🟢 Normal | -0.050 |  |
| 2026-12-31 12:00:56 | Thanthirimale (Malwathu Oya) | 1.39 | 🟢 Normal | 0.000 |  |
| 2026-12-31 12:00:42 | Moraketiya (Walawe Ganga) | 1.85 | 🟢 Normal | -0.344 |  |
| 2026-12-31 11:42:09 | Horowpothana (Yan Oya) | 2.79 | 🟢 Normal | -0.193 |  |

## Latest by Station

*⌛ = Latest measurement is older than **24 hours**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-31 12:05:10 | Deraniyagala (Kelani Ganga) | 0.47 | 🟢 Normal | 0.040 | 🔺 Rising |
| 2026-12-31 12:02:46 | Kithulgala (Kelani Ganga) | 1.45 | 🟢 Normal | 0.020 | 🔺 Rising |
| 2026-12-31 12:06:08 | Wellawaya (Kirindi Oya) | 1.41 | 🟢 Normal | 0.000 |  |
| 2026-12-31 12:02:04 | Yaka Wewa (Ma Oya) | 0.60 | 🟢 Normal | 0.000 |  |
| 2026-12-31 12:02:42 | Giriulla (Maha Oya) | 1.15 | 🟢 Normal | 0.000 |  |
| 2026-12-31 12:05:38 | Galgamuwa (Mee Oya) | 0.36 | 🟢 Normal | 0.000 |  |
| 2026-12-31 12:01:40 | Pitabeddara (Nilwala Ganga) | 1.12 | 🟢 Normal | 0.000 |  |
| 2026-12-31 12:05:08 | Baddegama (Gin Ganga) | 2.18 | 🟢 Normal | 0.000 |  |
| 2026-12-31 12:04:48 | Glencourse (Kelani Ganga) | 9.00 | 🟢 Normal | 0.000 |  |
| 2026-12-31 12:01:27 | Dunamale (Aththanagalu Oya) | 0.98 | 🟢 Normal | 0.000 |  |
| 2026-12-31 12:05:15 | Holombuwa (Kelani Ganga) | 0.46 | 🟢 Normal | 0.000 |  |
| 2026-12-31 12:00:56 | Thanthirimale (Malwathu Oya) | 1.39 | 🟢 Normal | 0.000 |  |
| 2026-12-31 12:04:50 | Urawa (Nilwala Ganga) | 0.59 | 🟢 Normal | 0.000 |  |
| 2026-12-31 12:02:09 | Kuda Oya (Kirindi Oya) | 1.64 | 🟢 Normal | 0.000 |  |
| 2026-12-31 12:06:38 | Katharagama (Menik Ganga) | 0.41 | 🟢 Normal | -0.009 |  |
| 2026-12-31 12:02:55 | Nakkala (Kumbukkan Oya) | 1.58 | 🟢 Normal | -0.010 |  |
| 2026-12-31 12:03:27 | Nawalapitiya (Mahaweli Ganga) | 1.01 | 🟢 Normal | -0.010 |  |
| 2026-12-31 12:05:50 | Norwood (Kelani Ganga) | 0.76 | 🟢 Normal | -0.010 |  |
| 2026-12-31 12:05:33 | Padiyathalawa (Maduru Oya) | 1.43 | 🟢 Normal | -0.010 |  |
| 2026-12-31 12:02:24 | Badalgama (Maha Oya) | 2.31 | 🟢 Normal | -0.010 |  |
| 2026-12-31 12:03:12 | Thanamalwila (Kirindi Oya) | 1.62 | 🟢 Normal | -0.010 |  |
| 2026-12-31 12:04:12 | Moragaswewa (Deduru Oya) | 0.96 | 🟢 Normal | -0.011 |  |
| 2026-12-31 12:02:15 | Siyambalanduwa (Heda Oya) | 1.50 | 🟢 Normal | -0.019 |  |
| 2026-12-31 12:04:06 | Panadugama (Nilwala Ganga) | 3.23 | 🟢 Normal | -0.020 |  |
| 2026-12-31 12:02:19 | Thaldena (Mahaweli Ganga) | 1.13 | 🟢 Normal | -0.021 |  |
| 2026-12-31 12:04:31 | Thawalama (Gin Ganga) | 1.64 | 🟢 Normal | -0.031 |  |
| 2026-12-31 12:07:38 | Rathnapura (Kalu Ganga) | 1.61 | 🟢 Normal | -0.037 |  |
| 2026-12-31 12:02:34 | Hanwella (Kelani Ganga) | 1.00 | 🟢 Normal | -0.040 |  |
| 2026-12-31 12:04:10 | Manampitiya (Mahaweli Ganga) | 2.88 | 🟢 Normal | -0.048 |  |
| 2026-12-31 12:03:23 | Ellagawa (Kalu Ganga) | 5.33 | 🟢 Normal | -0.050 |  |
| 2026-12-31 12:01:15 | Weraganthota (Mahaweli Ganga) | -0.51 | 🟢 Normal | -0.050 |  |
| 2026-12-31 12:04:17 | Kalawellawa (Millakanda) (Kalu Ganga) | 2.95 | 🟢 Normal | -0.050 |  |
| 2026-12-31 12:01:35 | Peradeniya (Mahaweli Ganga) | 1.80 | 🟢 Normal | -0.054 |  |
| 2026-12-31 12:04:18 | Nagalagam Street (Kelani Ganga) | 0.15 | 🟢 Normal | -0.062 |  |
| 2026-12-31 12:11:16 | Thalgahagoda (Nilwala Ganga) | 0.46 | 🟢 Normal | -0.069 |  |
| 2026-12-31 12:07:36 | Putupaula (Kalu Ganga) | 0.58 | 🟢 Normal | -0.078 |  |
| 2026-12-31 10:06:11 | Magura (Kalu Ganga) | 1.86 | 🟢 Normal | -0.159 |  |
| 2026-12-31 12:03:54 | Horowpothana (Yan Oya) | 2.72 | 🟢 Normal | -0.193 |  |
| 2026-12-31 12:00:42 | Moraketiya (Walawe Ganga) | 1.85 | 🟢 Normal | -0.344 |  |

## River Water Level Charts by Station

### Deraniyagala (Kelani Ganga)

![Deraniyagala](images/stations/deraniyagala.png)

### Kithulgala (Kelani Ganga)

![Kithulgala](images/stations/kithulgala.png)

### Wellawaya (Kirindi Oya)

![Wellawaya](images/stations/wellawaya.png)

### Yaka Wewa (Ma Oya)

![Yaka Wewa](images/stations/yaka-wewa.png)

### Giriulla (Maha Oya)

![Giriulla](images/stations/giriulla.png)

### Galgamuwa (Mee Oya)

![Galgamuwa](images/stations/galgamuwa.png)

### Pitabeddara (Nilwala Ganga)

![Pitabeddara](images/stations/pitabeddara.png)

### Baddegama (Gin Ganga)

![Baddegama](images/stations/baddegama.png)

### Glencourse (Kelani Ganga)

![Glencourse](images/stations/glencourse.png)

### Dunamale (Aththanagalu Oya)

![Dunamale](images/stations/dunamale.png)

### Holombuwa (Kelani Ganga)

![Holombuwa](images/stations/holombuwa.png)

### Thanthirimale (Malwathu Oya)

![Thanthirimale](images/stations/thanthirimale.png)

### Urawa (Nilwala Ganga)

![Urawa](images/stations/urawa.png)

### Kuda Oya (Kirindi Oya)

![Kuda Oya](images/stations/kuda-oya.png)

### Katharagama (Menik Ganga)

![Katharagama](images/stations/katharagama.png)

### Nakkala (Kumbukkan Oya)

![Nakkala](images/stations/nakkala.png)

### Nawalapitiya (Mahaweli Ganga)

![Nawalapitiya](images/stations/nawalapitiya.png)

### Norwood (Kelani Ganga)

![Norwood](images/stations/norwood.png)

### Padiyathalawa (Maduru Oya)

![Padiyathalawa](images/stations/padiyathalawa.png)

### Badalgama (Maha Oya)

![Badalgama](images/stations/badalgama.png)

### Thanamalwila (Kirindi Oya)

![Thanamalwila](images/stations/thanamalwila.png)

### Moragaswewa (Deduru Oya)

![Moragaswewa](images/stations/moragaswewa.png)

### Siyambalanduwa (Heda Oya)

![Siyambalanduwa](images/stations/siyambalanduwa.png)

### Panadugama (Nilwala Ganga)

![Panadugama](images/stations/panadugama.png)

### Thaldena (Mahaweli Ganga)

![Thaldena](images/stations/thaldena.png)

### Thawalama (Gin Ganga)

![Thawalama](images/stations/thawalama.png)

### Rathnapura (Kalu Ganga)

![Rathnapura](images/stations/rathnapura.png)

### Hanwella (Kelani Ganga)

![Hanwella](images/stations/hanwella.png)

### Manampitiya (Mahaweli Ganga)

![Manampitiya](images/stations/manampitiya.png)

### Ellagawa (Kalu Ganga)

![Ellagawa](images/stations/ellagawa.png)

### Weraganthota (Mahaweli Ganga)

![Weraganthota](images/stations/weraganthota.png)

### Kalawellawa (Millakanda) (Kalu Ganga)

![Kalawellawa (Millakanda)](images/stations/kalawellawa-(millakanda).png)

### Peradeniya (Mahaweli Ganga)

![Peradeniya](images/stations/peradeniya.png)

### Nagalagam Street (Kelani Ganga)

![Nagalagam Street](images/stations/nagalagam-street.png)

### Thalgahagoda (Nilwala Ganga)

![Thalgahagoda](images/stations/thalgahagoda.png)

### Putupaula (Kalu Ganga)

![Putupaula](images/stations/putupaula.png)

### Magura (Kalu Ganga)

![Magura](images/stations/magura.png)

### Horowpothana (Yan Oya)

![Horowpothana](images/stations/horowpothana.png)

### Moraketiya (Walawe Ganga)

![Moraketiya](images/stations/moraketiya.png)

![Maintainer](https://img.shields.io/badge/maintainer-nuuuwan-red)
![MadeWith](https://img.shields.io/badge/made_with-python-blue)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)