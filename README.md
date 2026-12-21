# lk_irrigation 🇱🇰

![Status: Live](https://img.shields.io/badge/status-live-brightgreen)
![LastUpdated](https://img.shields.io/badge/last_updated-2026--12--21_18:16:20-green)

Realtime Data about *River Water Levels* in Sri Lanka, from the [Irrigation Deptartment](https://www.irrigation.gov.lk)'s [Hydrology and Disaster Management](https://www.irrigation.gov.lk/web/index.php?option=com_content&view=article&id=27&Itemid=128&lang=en) Division.

- [Complete Dataset](data/rwlds) with **348,786 measurements** from **39** stations.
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
| 2026-12-21 18:16:20 | Urawa (Nilwala Ganga) | 0.87 | 🟢 Normal | -0.010 |  |
| 2026-12-21 18:13:33 | Dunamale (Aththanagalu Oya) | 1.05 | 🟢 Normal | 0.000 |  |
| 2026-12-21 18:08:33 | Thalgahagoda (Nilwala Ganga) | 0.50 | 🟢 Normal | -0.027 |  |
| 2026-12-21 18:07:46 | Panadugama (Nilwala Ganga) | 3.14 | 🟢 Normal | -0.012 |  |
| 2026-12-21 18:05:34 | Thanamalwila (Kirindi Oya) | 1.01 | 🟢 Normal | 0.000 |  |
| 2026-12-21 18:04:56 | Padiyathalawa (Maduru Oya) | 1.05 | 🟢 Normal | 0.012 | 🔺 Rising |
| 2026-12-21 18:04:54 | Galgamuwa (Mee Oya) | 0.35 | 🟢 Normal | 0.000 |  |
| 2026-12-21 18:04:10 | Holombuwa (Kelani Ganga) | 0.54 | 🟢 Normal | -0.010 |  |
| 2026-12-21 18:04:07 | Wellawaya (Kirindi Oya) | 0.98 | 🟢 Normal | -0.009 |  |
| 2026-12-21 18:03:42 | Nagalagam Street (Kelani Ganga) | 0.21 | 🟢 Normal | -0.029 |  |
| 2026-12-21 18:03:42 | Kithulgala (Kelani Ganga) | 1.86 | 🟢 Normal | -0.042 |  |
| 2026-12-21 18:03:41 | Deraniyagala (Kelani Ganga) | 0.47 | 🟢 Normal | -0.010 |  |
| 2026-12-21 18:03:32 | Baddegama (Gin Ganga) | 1.08 | 🟢 Normal | -0.010 |  |
| 2026-12-21 18:03:31 | Rathnapura (Kalu Ganga) | 1.11 | 🟢 Normal | 0.000 |  |
| 2026-12-21 18:03:26 | Glencourse (Kelani Ganga) | 9.41 | 🟢 Normal | -0.021 |  |
| 2026-12-21 18:03:17 | Dunamale (Aththanagalu Oya) | 1.05 | 🟢 Normal | 0.000 |  |
| 2026-12-21 18:03:14 | Hanwella (Kelani Ganga) | 1.17 | 🟢 Normal | 0.000 |  |
| 2026-12-21 18:03:08 | Moraketiya (Walawe Ganga) | 2.45 | 🟢 Normal | 0.050 | 🔺 Rising |
| 2026-12-21 18:03:03 | Weraganthota (Mahaweli Ganga) | -1.62 | 🟢 Normal | -0.041 |  |
| 2026-12-21 18:02:59 | Ellagawa (Kalu Ganga) | 4.60 | 🟢 Normal | -0.010 |  |
| 2026-12-21 18:02:57 | Katharagama (Menik Ganga) | 0.42 | 🟢 Normal | 0.000 |  |
| 2026-12-21 18:02:51 | Magura (Kalu Ganga) | 1.19 | 🟢 Normal | 0.000 |  |
| 2026-12-21 18:02:41 | Manampitiya (Mahaweli Ganga) | 2.36 | 🟢 Normal | -0.021 |  |
| 2026-12-21 18:02:33 | Putupaula (Kalu Ganga) | 0.27 | 🟢 Normal | -0.059 |  |
| 2026-12-21 18:02:32 | Kalawellawa (Millakanda) (Kalu Ganga) | 2.01 | 🟢 Normal | -0.010 |  |
| 2026-12-21 18:02:26 | Thanthirimale (Malwathu Oya) | 1.38 | 🟢 Normal | -0.020 |  |
| 2026-12-21 18:02:24 | Pitabeddara (Nilwala Ganga) | 1.03 | 🟢 Normal | -0.010 |  |
| 2026-12-21 18:02:15 | Nakkala (Kumbukkan Oya) | 1.13 | 🟢 Normal | -0.010 |  |
| 2026-12-21 18:02:13 | Norwood (Kelani Ganga) | 0.71 | 🟢 Normal | 0.000 |  |
| 2026-12-21 18:02:12 | Peradeniya (Mahaweli Ganga) | 2.10 | 🟢 Normal | 0.112 | 🔺 Rising |
| 2026-12-21 18:02:11 | Badalgama (Maha Oya) | 2.50 | 🟢 Normal | -0.010 |  |
| 2026-12-21 18:02:02 | Moragaswewa (Deduru Oya) | 1.11 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-21 18:01:34 | Thawalama (Gin Ganga) | 1.41 | 🟢 Normal | -0.010 |  |
| 2026-12-21 18:01:32 | Giriulla (Maha Oya) | 1.29 | 🟢 Normal | 0.000 |  |
| 2026-12-21 18:01:21 | Kuda Oya (Kirindi Oya) | 1.46 | 🟢 Normal | 0.000 |  |
| 2026-12-21 18:01:19 | Horowpothana (Yan Oya) | 2.12 | 🟢 Normal | 0.000 |  |
| 2026-12-21 18:01:15 | Yaka Wewa (Ma Oya) | 0.56 | 🟢 Normal | 0.000 |  |
| 2026-12-21 18:01:11 | Thaldena (Mahaweli Ganga) | 0.77 | 🟢 Normal | 0.000 |  |
| 2026-12-21 18:01:07 | Nawalapitiya (Mahaweli Ganga) | 1.05 | 🟢 Normal | 0.000 |  |
| 2026-12-21 18:00:58 | Siyambalanduwa (Heda Oya) | 0.81 | 🟢 Normal | 0.000 |  |

## Latest by Station

*⌛ = Latest measurement is older than **24 hours**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-21 18:02:12 | Peradeniya (Mahaweli Ganga) | 2.10 | 🟢 Normal | 0.112 | 🔺 Rising |
| 2026-12-21 18:03:08 | Moraketiya (Walawe Ganga) | 2.45 | 🟢 Normal | 0.050 | 🔺 Rising |
| 2026-12-21 18:04:56 | Padiyathalawa (Maduru Oya) | 1.05 | 🟢 Normal | 0.012 | 🔺 Rising |
| 2026-12-21 18:02:02 | Moragaswewa (Deduru Oya) | 1.11 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-21 18:01:07 | Nawalapitiya (Mahaweli Ganga) | 1.05 | 🟢 Normal | 0.000 |  |
| 2026-12-21 18:01:15 | Yaka Wewa (Ma Oya) | 0.56 | 🟢 Normal | 0.000 |  |
| 2026-12-21 18:01:32 | Giriulla (Maha Oya) | 1.29 | 🟢 Normal | 0.000 |  |
| 2026-12-21 18:01:19 | Horowpothana (Yan Oya) | 2.12 | 🟢 Normal | 0.000 |  |
| 2026-12-21 18:04:54 | Galgamuwa (Mee Oya) | 0.35 | 🟢 Normal | 0.000 |  |
| 2026-12-21 18:02:51 | Magura (Kalu Ganga) | 1.19 | 🟢 Normal | 0.000 |  |
| 2026-12-21 18:02:13 | Norwood (Kelani Ganga) | 0.71 | 🟢 Normal | 0.000 |  |
| 2026-12-21 18:03:14 | Hanwella (Kelani Ganga) | 1.17 | 🟢 Normal | 0.000 |  |
| 2026-12-21 18:00:58 | Siyambalanduwa (Heda Oya) | 0.81 | 🟢 Normal | 0.000 |  |
| 2026-12-21 18:13:33 | Dunamale (Aththanagalu Oya) | 1.05 | 🟢 Normal | 0.000 |  |
| 2026-12-21 18:01:11 | Thaldena (Mahaweli Ganga) | 0.77 | 🟢 Normal | 0.000 |  |
| 2026-12-21 18:02:57 | Katharagama (Menik Ganga) | 0.42 | 🟢 Normal | 0.000 |  |
| 2026-12-21 18:03:31 | Rathnapura (Kalu Ganga) | 1.11 | 🟢 Normal | 0.000 |  |
| 2026-12-21 18:01:21 | Kuda Oya (Kirindi Oya) | 1.46 | 🟢 Normal | 0.000 |  |
| 2026-12-21 18:05:34 | Thanamalwila (Kirindi Oya) | 1.01 | 🟢 Normal | 0.000 |  |
| 2026-12-21 18:04:07 | Wellawaya (Kirindi Oya) | 0.98 | 🟢 Normal | -0.009 |  |
| 2026-12-21 18:03:41 | Deraniyagala (Kelani Ganga) | 0.47 | 🟢 Normal | -0.010 |  |
| 2026-12-21 18:02:15 | Nakkala (Kumbukkan Oya) | 1.13 | 🟢 Normal | -0.010 |  |
| 2026-12-21 18:02:59 | Ellagawa (Kalu Ganga) | 4.60 | 🟢 Normal | -0.010 |  |
| 2026-12-21 18:01:34 | Thawalama (Gin Ganga) | 1.41 | 🟢 Normal | -0.010 |  |
| 2026-12-21 18:02:32 | Kalawellawa (Millakanda) (Kalu Ganga) | 2.01 | 🟢 Normal | -0.010 |  |
| 2026-12-21 18:16:20 | Urawa (Nilwala Ganga) | 0.87 | 🟢 Normal | -0.010 |  |
| 2026-12-21 18:02:24 | Pitabeddara (Nilwala Ganga) | 1.03 | 🟢 Normal | -0.010 |  |
| 2026-12-21 18:03:32 | Baddegama (Gin Ganga) | 1.08 | 🟢 Normal | -0.010 |  |
| 2026-12-21 18:04:10 | Holombuwa (Kelani Ganga) | 0.54 | 🟢 Normal | -0.010 |  |
| 2026-12-21 18:02:11 | Badalgama (Maha Oya) | 2.50 | 🟢 Normal | -0.010 |  |
| 2026-12-21 18:07:46 | Panadugama (Nilwala Ganga) | 3.14 | 🟢 Normal | -0.012 |  |
| 2026-12-21 18:02:26 | Thanthirimale (Malwathu Oya) | 1.38 | 🟢 Normal | -0.020 |  |
| 2026-12-21 18:03:26 | Glencourse (Kelani Ganga) | 9.41 | 🟢 Normal | -0.021 |  |
| 2026-12-21 18:02:41 | Manampitiya (Mahaweli Ganga) | 2.36 | 🟢 Normal | -0.021 |  |
| 2026-12-21 18:08:33 | Thalgahagoda (Nilwala Ganga) | 0.50 | 🟢 Normal | -0.027 |  |
| 2026-12-21 18:03:42 | Nagalagam Street (Kelani Ganga) | 0.21 | 🟢 Normal | -0.029 |  |
| 2026-12-21 18:03:03 | Weraganthota (Mahaweli Ganga) | -1.62 | 🟢 Normal | -0.041 |  |
| 2026-12-21 18:03:42 | Kithulgala (Kelani Ganga) | 1.86 | 🟢 Normal | -0.042 |  |
| 2026-12-21 18:02:33 | Putupaula (Kalu Ganga) | 0.27 | 🟢 Normal | -0.059 |  |

## River Water Level Charts by Station

### Peradeniya (Mahaweli Ganga)

![Peradeniya](images/stations/peradeniya.png)

### Moraketiya (Walawe Ganga)

![Moraketiya](images/stations/moraketiya.png)

### Padiyathalawa (Maduru Oya)

![Padiyathalawa](images/stations/padiyathalawa.png)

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

### Galgamuwa (Mee Oya)

![Galgamuwa](images/stations/galgamuwa.png)

### Magura (Kalu Ganga)

![Magura](images/stations/magura.png)

### Norwood (Kelani Ganga)

![Norwood](images/stations/norwood.png)

### Hanwella (Kelani Ganga)

![Hanwella](images/stations/hanwella.png)

### Siyambalanduwa (Heda Oya)

![Siyambalanduwa](images/stations/siyambalanduwa.png)

### Dunamale (Aththanagalu Oya)

![Dunamale](images/stations/dunamale.png)

### Thaldena (Mahaweli Ganga)

![Thaldena](images/stations/thaldena.png)

### Katharagama (Menik Ganga)

![Katharagama](images/stations/katharagama.png)

### Rathnapura (Kalu Ganga)

![Rathnapura](images/stations/rathnapura.png)

### Kuda Oya (Kirindi Oya)

![Kuda Oya](images/stations/kuda-oya.png)

### Thanamalwila (Kirindi Oya)

![Thanamalwila](images/stations/thanamalwila.png)

### Wellawaya (Kirindi Oya)

![Wellawaya](images/stations/wellawaya.png)

### Deraniyagala (Kelani Ganga)

![Deraniyagala](images/stations/deraniyagala.png)

### Nakkala (Kumbukkan Oya)

![Nakkala](images/stations/nakkala.png)

### Ellagawa (Kalu Ganga)

![Ellagawa](images/stations/ellagawa.png)

### Thawalama (Gin Ganga)

![Thawalama](images/stations/thawalama.png)

### Kalawellawa (Millakanda) (Kalu Ganga)

![Kalawellawa (Millakanda)](images/stations/kalawellawa-(millakanda).png)

### Urawa (Nilwala Ganga)

![Urawa](images/stations/urawa.png)

### Pitabeddara (Nilwala Ganga)

![Pitabeddara](images/stations/pitabeddara.png)

### Baddegama (Gin Ganga)

![Baddegama](images/stations/baddegama.png)

### Holombuwa (Kelani Ganga)

![Holombuwa](images/stations/holombuwa.png)

### Badalgama (Maha Oya)

![Badalgama](images/stations/badalgama.png)

### Panadugama (Nilwala Ganga)

![Panadugama](images/stations/panadugama.png)

### Thanthirimale (Malwathu Oya)

![Thanthirimale](images/stations/thanthirimale.png)

### Glencourse (Kelani Ganga)

![Glencourse](images/stations/glencourse.png)

### Manampitiya (Mahaweli Ganga)

![Manampitiya](images/stations/manampitiya.png)

### Thalgahagoda (Nilwala Ganga)

![Thalgahagoda](images/stations/thalgahagoda.png)

### Nagalagam Street (Kelani Ganga)

![Nagalagam Street](images/stations/nagalagam-street.png)

### Weraganthota (Mahaweli Ganga)

![Weraganthota](images/stations/weraganthota.png)

### Kithulgala (Kelani Ganga)

![Kithulgala](images/stations/kithulgala.png)

### Putupaula (Kalu Ganga)

![Putupaula](images/stations/putupaula.png)

![Maintainer](https://img.shields.io/badge/maintainer-nuuuwan-red)
![MadeWith](https://img.shields.io/badge/made_with-python-blue)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)