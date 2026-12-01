# lk_irrigation 🇱🇰

![Status: Live](https://img.shields.io/badge/status-live-brightgreen)
![LastUpdated](https://img.shields.io/badge/last_updated-2026--12--01_16:21:22-green)

Realtime Data about *River Water Levels* in Sri Lanka, from the [Irrigation Deptartment](https://www.irrigation.gov.lk)'s [Hydrology and Disaster Management](https://www.irrigation.gov.lk/web/index.php?option=com_content&view=article&id=27&Itemid=128&lang=en) Division.

- [Complete Dataset](data/rwlds) with **330,793 measurements** from **39** stations.
- [Scrape and load logic](src/lk_irrigation/rwld/RiverWaterLevelDataLoadMixin.py)
- [Original Data source](https://www.arcgis.com/apps/dashboards/2cffe83c9ff5497d97375498bdf3ff38)

🇱🇰 River water alerts: No active alerts.
Source: Sri Lanka Irrigation Department https://www.irrigation.gov.lk
Repo: https://github.com/nuuuwan/lk_irrigation
## River Water Level Map

![River Water Level Map](images/map.png)

## Latest measurements

*There were **37** measurements in the last **1 hour**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-01 16:21:22 | Thalgahagoda (Nilwala Ganga) | 1.24 | 🟢 Normal | -0.017 |  |
| 2026-12-01 16:09:42 | Thawalama (Gin Ganga) | 1.78 | 🟢 Normal | 0.000 |  |
| 2026-12-01 16:08:14 | Norwood (Kelani Ganga) | 0.79 | 🟢 Normal | 0.000 |  |
| 2026-12-01 16:07:48 | Peradeniya (Mahaweli Ganga) | 2.41 | 🟢 Normal | -0.019 |  |
| 2026-12-01 16:07:41 | Moraketiya (Walawe Ganga) | 1.10 | 🟢 Normal | 0.000 |  |
| 2026-12-01 16:06:53 | Badalgama (Maha Oya) | 2.68 | 🟢 Normal | 0.000 |  |
| 2026-12-01 16:06:29 | Kithulgala (Kelani Ganga) | 1.76 | 🟢 Normal | 0.000 |  |
| 2026-12-01 16:06:26 | Urawa (Nilwala Ganga) | 0.95 | 🟢 Normal | 0.000 |  |
| 2026-12-01 16:05:45 | Kuda Oya (Kirindi Oya) | 1.54 | 🟢 Normal | -0.019 |  |
| 2026-12-01 16:05:40 | Galgamuwa (Mee Oya) | 0.14 | 🟢 Normal | 0.000 |  |
| 2026-12-01 16:05:08 | Thanamalwila (Kirindi Oya) | 1.29 | 🟢 Normal | 0.000 |  |
| 2026-12-01 16:04:50 | Yaka Wewa (Ma Oya) | 0.49 | 🟢 Normal | 0.018 | 🔺 Rising |
| 2026-12-01 16:04:22 | Holombuwa (Kelani Ganga) | 0.70 | 🟢 Normal | -0.010 |  |
| 2026-12-01 16:04:04 | Magura (Kalu Ganga) | 1.97 | 🟢 Normal | -0.020 |  |
| 2026-12-01 16:03:41 | Moragaswewa (Deduru Oya) | 0.55 | 🟢 Normal | 0.000 |  |
| 2026-12-01 16:03:38 | Putupaula (Kalu Ganga) | 0.70 | 🟢 Normal | -0.020 |  |
| 2026-12-01 16:03:30 | Glencourse (Kelani Ganga) | 9.78 | 🟢 Normal | -0.073 |  |
| 2026-12-01 16:03:28 | Rathnapura (Kalu Ganga) | 1.59 | 🟢 Normal | -0.010 |  |
| 2026-12-01 16:03:26 | Wellawaya (Kirindi Oya) | 1.19 | 🟢 Normal | -0.010 |  |
| 2026-12-01 16:03:23 | Dunamale (Aththanagalu Oya) | 1.91 | 🟢 Normal | -0.081 |  |
| 2026-12-01 16:03:17 | Deraniyagala (Kelani Ganga) | 0.60 | 🟢 Normal | 0.000 |  |
| 2026-12-01 16:02:48 | Ellagawa (Kalu Ganga) | 5.20 | 🟢 Normal | -0.011 |  |
| 2026-12-01 16:02:43 | Hanwella (Kelani Ganga) | 1.65 | 🟢 Normal | 0.000 |  |
| 2026-12-01 16:02:42 | Giriulla (Maha Oya) | 1.41 | 🟢 Normal | 0.000 |  |
| 2026-12-01 16:02:18 | Katharagama (Menik Ganga) | 0.53 | 🟢 Normal | -0.010 |  |
| 2026-12-01 16:02:16 | Nakkala (Kumbukkan Oya) | 0.80 | 🟢 Normal | 0.000 |  |
| 2026-12-01 16:02:13 | Kalawellawa (Millakanda) (Kalu Ganga) | 3.42 | 🟢 Normal | -0.031 |  |
| 2026-12-01 16:02:05 | Weraganthota (Mahaweli Ganga) | -2.02 | 🟢 Normal | 0.000 |  |
| 2026-12-01 16:02:03 | Nawalapitiya (Mahaweli Ganga) | 1.13 | 🟢 Normal | 0.000 |  |
| 2026-12-01 16:02:02 | Thaldena (Mahaweli Ganga) | 0.40 | 🟢 Normal | -0.030 |  |
| 2026-12-01 16:01:42 | Pitabeddara (Nilwala Ganga) | 1.31 | 🟢 Normal | -0.020 |  |
| 2026-12-01 16:01:38 | Nagalagam Street (Kelani Ganga) | 0.52 | 🟢 Normal | 0.100 | 🔺 Rising |
| 2026-12-01 16:01:32 | Manampitiya (Mahaweli Ganga) | 1.12 | 🟢 Normal | 0.020 | 🔺 Rising |
| 2026-12-01 16:01:11 | Horowpothana (Yan Oya) | 1.90 | 🟢 Normal | 0.000 |  |
| 2026-12-01 16:01:10 | Baddegama (Gin Ganga) | 1.70 | 🟢 Normal | -0.082 |  |
| 2026-12-01 16:01:06 | Siyambalanduwa (Heda Oya) | 0.60 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-01 16:00:49 | Thanthirimale (Malwathu Oya) | 1.07 | 🟢 Normal | -0.010 |  |

## Latest by Station

*⌛ = Latest measurement is older than **24 hours**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-01 16:01:38 | Nagalagam Street (Kelani Ganga) | 0.52 | 🟢 Normal | 0.100 | 🔺 Rising |
| 2026-12-01 16:01:32 | Manampitiya (Mahaweli Ganga) | 1.12 | 🟢 Normal | 0.020 | 🔺 Rising |
| 2026-12-01 16:04:50 | Yaka Wewa (Ma Oya) | 0.49 | 🟢 Normal | 0.018 | 🔺 Rising |
| 2026-12-01 16:01:06 | Siyambalanduwa (Heda Oya) | 0.60 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-01 16:06:29 | Kithulgala (Kelani Ganga) | 1.76 | 🟢 Normal | 0.000 |  |
| 2026-12-01 16:02:05 | Weraganthota (Mahaweli Ganga) | -2.02 | 🟢 Normal | 0.000 |  |
| 2026-12-01 16:02:16 | Nakkala (Kumbukkan Oya) | 0.80 | 🟢 Normal | 0.000 |  |
| 2026-12-01 16:03:41 | Moragaswewa (Deduru Oya) | 0.55 | 🟢 Normal | 0.000 |  |
| 2026-12-01 16:02:03 | Nawalapitiya (Mahaweli Ganga) | 1.13 | 🟢 Normal | 0.000 |  |
| 2026-12-01 16:02:42 | Giriulla (Maha Oya) | 1.41 | 🟢 Normal | 0.000 |  |
| 2026-12-01 16:01:11 | Horowpothana (Yan Oya) | 1.90 | 🟢 Normal | 0.000 |  |
| 2026-12-01 16:05:40 | Galgamuwa (Mee Oya) | 0.14 | 🟢 Normal | 0.000 |  |
| 2026-12-01 16:08:14 | Norwood (Kelani Ganga) | 0.79 | 🟢 Normal | 0.000 |  |
| 2026-12-01 16:02:43 | Hanwella (Kelani Ganga) | 1.65 | 🟢 Normal | 0.000 |  |
| 2026-12-01 16:03:17 | Deraniyagala (Kelani Ganga) | 0.60 | 🟢 Normal | 0.000 |  |
| 2026-12-01 15:03:28 | Padiyathalawa (Maduru Oya) | 0.40 | 🟢 Normal | 0.000 |  |
| 2026-12-01 16:07:41 | Moraketiya (Walawe Ganga) | 1.10 | 🟢 Normal | 0.000 |  |
| 2026-12-01 16:06:53 | Badalgama (Maha Oya) | 2.68 | 🟢 Normal | 0.000 |  |
| 2026-12-01 16:09:42 | Thawalama (Gin Ganga) | 1.78 | 🟢 Normal | 0.000 |  |
| 2026-12-01 16:06:26 | Urawa (Nilwala Ganga) | 0.95 | 🟢 Normal | 0.000 |  |
| 2026-12-01 16:05:08 | Thanamalwila (Kirindi Oya) | 1.29 | 🟢 Normal | 0.000 |  |
| 2026-12-01 16:03:26 | Wellawaya (Kirindi Oya) | 1.19 | 🟢 Normal | -0.010 |  |
| 2026-12-01 16:04:22 | Holombuwa (Kelani Ganga) | 0.70 | 🟢 Normal | -0.010 |  |
| 2026-12-01 16:03:28 | Rathnapura (Kalu Ganga) | 1.59 | 🟢 Normal | -0.010 |  |
| 2026-12-01 16:00:49 | Thanthirimale (Malwathu Oya) | 1.07 | 🟢 Normal | -0.010 |  |
| 2026-12-01 16:02:18 | Katharagama (Menik Ganga) | 0.53 | 🟢 Normal | -0.010 |  |
| 2026-12-01 16:02:48 | Ellagawa (Kalu Ganga) | 5.20 | 🟢 Normal | -0.011 |  |
| 2026-12-01 16:21:22 | Thalgahagoda (Nilwala Ganga) | 1.24 | 🟢 Normal | -0.017 |  |
| 2026-12-01 16:05:45 | Kuda Oya (Kirindi Oya) | 1.54 | 🟢 Normal | -0.019 |  |
| 2026-12-01 16:07:48 | Peradeniya (Mahaweli Ganga) | 2.41 | 🟢 Normal | -0.019 |  |
| 2026-12-01 16:04:04 | Magura (Kalu Ganga) | 1.97 | 🟢 Normal | -0.020 |  |
| 2026-12-01 16:03:38 | Putupaula (Kalu Ganga) | 0.70 | 🟢 Normal | -0.020 |  |
| 2026-12-01 16:01:42 | Pitabeddara (Nilwala Ganga) | 1.31 | 🟢 Normal | -0.020 |  |
| 2026-12-01 15:04:46 | Panadugama (Nilwala Ganga) | 4.55 | 🟢 Normal | -0.020 |  |
| 2026-12-01 16:02:02 | Thaldena (Mahaweli Ganga) | 0.40 | 🟢 Normal | -0.030 |  |
| 2026-12-01 16:02:13 | Kalawellawa (Millakanda) (Kalu Ganga) | 3.42 | 🟢 Normal | -0.031 |  |
| 2026-12-01 16:03:30 | Glencourse (Kelani Ganga) | 9.78 | 🟢 Normal | -0.073 |  |
| 2026-12-01 16:03:23 | Dunamale (Aththanagalu Oya) | 1.91 | 🟢 Normal | -0.081 |  |
| 2026-12-01 16:01:10 | Baddegama (Gin Ganga) | 1.70 | 🟢 Normal | -0.082 |  |

## River Water Level Charts by Station

### Nagalagam Street (Kelani Ganga)

![Nagalagam Street](images/stations/nagalagam-street.png)

### Manampitiya (Mahaweli Ganga)

![Manampitiya](images/stations/manampitiya.png)

### Yaka Wewa (Ma Oya)

![Yaka Wewa](images/stations/yaka-wewa.png)

### Siyambalanduwa (Heda Oya)

![Siyambalanduwa](images/stations/siyambalanduwa.png)

### Kithulgala (Kelani Ganga)

![Kithulgala](images/stations/kithulgala.png)

### Weraganthota (Mahaweli Ganga)

![Weraganthota](images/stations/weraganthota.png)

### Nakkala (Kumbukkan Oya)

![Nakkala](images/stations/nakkala.png)

### Moragaswewa (Deduru Oya)

![Moragaswewa](images/stations/moragaswewa.png)

### Nawalapitiya (Mahaweli Ganga)

![Nawalapitiya](images/stations/nawalapitiya.png)

### Giriulla (Maha Oya)

![Giriulla](images/stations/giriulla.png)

### Horowpothana (Yan Oya)

![Horowpothana](images/stations/horowpothana.png)

### Galgamuwa (Mee Oya)

![Galgamuwa](images/stations/galgamuwa.png)

### Norwood (Kelani Ganga)

![Norwood](images/stations/norwood.png)

### Hanwella (Kelani Ganga)

![Hanwella](images/stations/hanwella.png)

### Deraniyagala (Kelani Ganga)

![Deraniyagala](images/stations/deraniyagala.png)

### Padiyathalawa (Maduru Oya)

![Padiyathalawa](images/stations/padiyathalawa.png)

### Moraketiya (Walawe Ganga)

![Moraketiya](images/stations/moraketiya.png)

### Badalgama (Maha Oya)

![Badalgama](images/stations/badalgama.png)

### Thawalama (Gin Ganga)

![Thawalama](images/stations/thawalama.png)

### Urawa (Nilwala Ganga)

![Urawa](images/stations/urawa.png)

### Thanamalwila (Kirindi Oya)

![Thanamalwila](images/stations/thanamalwila.png)

### Wellawaya (Kirindi Oya)

![Wellawaya](images/stations/wellawaya.png)

### Holombuwa (Kelani Ganga)

![Holombuwa](images/stations/holombuwa.png)

### Rathnapura (Kalu Ganga)

![Rathnapura](images/stations/rathnapura.png)

### Thanthirimale (Malwathu Oya)

![Thanthirimale](images/stations/thanthirimale.png)

### Katharagama (Menik Ganga)

![Katharagama](images/stations/katharagama.png)

### Ellagawa (Kalu Ganga)

![Ellagawa](images/stations/ellagawa.png)

### Thalgahagoda (Nilwala Ganga)

![Thalgahagoda](images/stations/thalgahagoda.png)

### Kuda Oya (Kirindi Oya)

![Kuda Oya](images/stations/kuda-oya.png)

### Peradeniya (Mahaweli Ganga)

![Peradeniya](images/stations/peradeniya.png)

### Magura (Kalu Ganga)

![Magura](images/stations/magura.png)

### Putupaula (Kalu Ganga)

![Putupaula](images/stations/putupaula.png)

### Pitabeddara (Nilwala Ganga)

![Pitabeddara](images/stations/pitabeddara.png)

### Panadugama (Nilwala Ganga)

![Panadugama](images/stations/panadugama.png)

### Thaldena (Mahaweli Ganga)

![Thaldena](images/stations/thaldena.png)

### Kalawellawa (Millakanda) (Kalu Ganga)

![Kalawellawa (Millakanda)](images/stations/kalawellawa-(millakanda).png)

### Glencourse (Kelani Ganga)

![Glencourse](images/stations/glencourse.png)

### Dunamale (Aththanagalu Oya)

![Dunamale](images/stations/dunamale.png)

### Baddegama (Gin Ganga)

![Baddegama](images/stations/baddegama.png)

![Maintainer](https://img.shields.io/badge/maintainer-nuuuwan-red)
![MadeWith](https://img.shields.io/badge/made_with-python-blue)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)