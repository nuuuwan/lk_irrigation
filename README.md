# lk_irrigation 🇱🇰

![Status: Live](https://img.shields.io/badge/status-live-brightgreen)
![LastUpdated](https://img.shields.io/badge/last_updated-2026--12--23_07:26:10-green)

Realtime Data about *River Water Levels* in Sri Lanka, from the [Irrigation Deptartment](https://www.irrigation.gov.lk)'s [Hydrology and Disaster Management](https://www.irrigation.gov.lk/web/index.php?option=com_content&view=article&id=27&Itemid=128&lang=en) Division.

- [Complete Dataset](data/rwlds) with **350,151 measurements** from **39** stations.
- [Scrape and load logic](src/lk_irrigation/rwld/RiverWaterLevelDataLoadMixin.py)
- [Original Data source](https://www.arcgis.com/apps/dashboards/2cffe83c9ff5497d97375498bdf3ff38)

🇱🇰 River water alerts: No active alerts.
Source: Sri Lanka Irrigation Department https://www.irrigation.gov.lk
Repo: https://github.com/nuuuwan/lk_irrigation
## River Water Level Map

![River Water Level Map](images/map.png)

## Latest measurements

*There were **42** measurements in the last **1 hour**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-23 07:26:10 | Pitabeddara (Nilwala Ganga) | 1.10 | 🟢 Normal | 0.000 |  |
| 2026-12-23 07:25:41 | Pitabeddara (Nilwala Ganga) | 1.10 | 🟢 Normal | 0.000 |  |
| 2026-12-23 07:18:44 | Kithulgala (Kelani Ganga) | 1.57 | 🟢 Normal | -0.029 |  |
| 2026-12-23 07:15:31 | Holombuwa (Kelani Ganga) | 0.50 | 🟢 Normal | 0.000 |  |
| 2026-12-23 07:13:41 | Pitabeddara (Nilwala Ganga) | 1.10 | 🟢 Normal | 0.000 |  |
| 2026-12-23 07:13:09 | Dunamale (Aththanagalu Oya) | 1.35 | 🟢 Normal | 0.000 |  |
| 2026-12-23 07:11:04 | Manampitiya (Mahaweli Ganga) | 1.83 | 🟢 Normal | -0.018 |  |
| 2026-12-23 07:11:02 | Yaka Wewa (Ma Oya) | 0.56 | 🟢 Normal | 0.000 |  |
| 2026-12-23 07:10:42 | Baddegama (Gin Ganga) | 1.57 | 🟢 Normal | -0.009 |  |
| 2026-12-23 07:10:20 | Norwood (Kelani Ganga) | 0.68 | 🟢 Normal | 0.000 |  |
| 2026-12-23 07:09:43 | Nakkala (Kumbukkan Oya) | 1.06 | 🟢 Normal | 0.000 |  |
| 2026-12-23 07:09:40 | Horowpothana (Yan Oya) | 2.32 | 🟢 Normal | 0.000 |  |
| 2026-12-23 07:08:37 | Padiyathalawa (Maduru Oya) | 0.87 | 🟢 Normal | 0.000 |  |
| 2026-12-23 07:08:28 | Urawa (Nilwala Ganga) | 0.80 | 🟢 Normal | 0.000 |  |
| 2026-12-23 07:07:58 | Thanamalwila (Kirindi Oya) | 1.28 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-23 07:06:55 | Thawalama (Gin Ganga) | 1.55 | 🟢 Normal | -0.027 |  |
| 2026-12-23 07:06:48 | Siyambalanduwa (Heda Oya) | 0.74 | 🟢 Normal | -0.010 |  |
| 2026-12-23 07:06:14 | Ellagawa (Kalu Ganga) | 4.50 | 🟢 Normal | 0.000 |  |
| 2026-12-23 07:06:10 | Galgamuwa (Mee Oya) | 0.38 | 🟢 Normal | 0.000 |  |
| 2026-12-23 07:06:07 | Magura (Kalu Ganga) | 1.12 | 🟢 Normal | 0.000 |  |
| 2026-12-23 07:05:53 | Panadugama (Nilwala Ganga) | 3.32 | 🟢 Normal | 0.181 | 🔺 Rising |
| 2026-12-23 07:05:42 | Rathnapura (Kalu Ganga) | 1.02 | 🟢 Normal | 0.000 |  |
| 2026-12-23 07:04:48 | Glencourse (Kelani Ganga) | 9.30 | 🟢 Normal | -0.039 |  |
| 2026-12-23 07:04:43 | Badalgama (Maha Oya) | 2.40 | 🟢 Normal | 0.000 |  |
| 2026-12-23 07:04:31 | Peradeniya (Mahaweli Ganga) | 2.00 | 🟢 Normal | -0.019 |  |
| 2026-12-23 07:03:49 | Katharagama (Menik Ganga) | 0.42 | 🟢 Normal | 0.000 |  |
| 2026-12-23 07:03:34 | Giriulla (Maha Oya) | 1.21 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-23 07:03:24 | Deraniyagala (Kelani Ganga) | 0.44 | 🟢 Normal | 0.000 |  |
| 2026-12-23 07:03:16 | Putupaula (Kalu Ganga) | 0.40 | 🟢 Normal | 0.039 | 🔺 Rising |
| 2026-12-23 07:03:12 | Nagalagam Street (Kelani Ganga) | 0.21 | 🟢 Normal | -0.066 |  |
| 2026-12-23 07:02:55 | Hanwella (Kelani Ganga) | 1.12 | 🟢 Normal | 0.000 |  |
| 2026-12-23 07:02:55 | Kalawellawa (Millakanda) (Kalu Ganga) | 2.43 | 🟢 Normal | 0.072 | 🔺 Rising |
| 2026-12-23 07:02:50 | Moraketiya (Walawe Ganga) | 1.70 | 🟢 Normal | 0.020 | 🔺 Rising |
| 2026-12-23 07:02:48 | Kuda Oya (Kirindi Oya) | 1.44 | 🟢 Normal | 0.000 |  |
| 2026-12-23 07:02:40 | Thaldena (Mahaweli Ganga) | 0.70 | 🟢 Normal | 0.000 |  |
| 2026-12-23 07:02:37 | Weraganthota (Mahaweli Ganga) | -1.36 | 🟢 Normal | -0.107 |  |
| 2026-12-23 07:02:34 | Nakkala (Kumbukkan Oya) | 1.06 | 🟢 Normal | 0.000 |  |
| 2026-12-23 07:01:50 | Thanthirimale (Malwathu Oya) | 1.37 | 🟢 Normal | -0.001 |  |
| 2026-12-23 07:01:38 | Moragaswewa (Deduru Oya) | 1.10 | 🟢 Normal | -0.010 |  |
| 2026-12-23 07:01:33 | Thalgahagoda (Nilwala Ganga) | 0.71 | 🟢 Normal | 0.024 | 🔺 Rising |
| 2026-12-23 07:01:22 | Wellawaya (Kirindi Oya) | 1.31 | 🟢 Normal | -0.010 |  |
| 2026-12-23 07:00:07 | Nawalapitiya (Mahaweli Ganga) | 1.01 | 🟢 Normal | 0.021 | 🔺 Rising |

## Latest by Station

*⌛ = Latest measurement is older than **24 hours**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-23 07:05:53 | Panadugama (Nilwala Ganga) | 3.32 | 🟢 Normal | 0.181 | 🔺 Rising |
| 2026-12-23 07:02:55 | Kalawellawa (Millakanda) (Kalu Ganga) | 2.43 | 🟢 Normal | 0.072 | 🔺 Rising |
| 2026-12-23 07:03:16 | Putupaula (Kalu Ganga) | 0.40 | 🟢 Normal | 0.039 | 🔺 Rising |
| 2026-12-23 07:01:33 | Thalgahagoda (Nilwala Ganga) | 0.71 | 🟢 Normal | 0.024 | 🔺 Rising |
| 2026-12-23 07:00:07 | Nawalapitiya (Mahaweli Ganga) | 1.01 | 🟢 Normal | 0.021 | 🔺 Rising |
| 2026-12-23 07:02:50 | Moraketiya (Walawe Ganga) | 1.70 | 🟢 Normal | 0.020 | 🔺 Rising |
| 2026-12-23 07:03:34 | Giriulla (Maha Oya) | 1.21 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-23 07:07:58 | Thanamalwila (Kirindi Oya) | 1.28 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-23 07:09:43 | Nakkala (Kumbukkan Oya) | 1.06 | 🟢 Normal | 0.000 |  |
| 2026-12-23 07:11:02 | Yaka Wewa (Ma Oya) | 0.56 | 🟢 Normal | 0.000 |  |
| 2026-12-23 07:09:40 | Horowpothana (Yan Oya) | 2.32 | 🟢 Normal | 0.000 |  |
| 2026-12-23 07:06:10 | Galgamuwa (Mee Oya) | 0.38 | 🟢 Normal | 0.000 |  |
| 2026-12-23 07:06:07 | Magura (Kalu Ganga) | 1.12 | 🟢 Normal | 0.000 |  |
| 2026-12-23 07:26:10 | Pitabeddara (Nilwala Ganga) | 1.10 | 🟢 Normal | 0.000 |  |
| 2026-12-23 07:10:20 | Norwood (Kelani Ganga) | 0.68 | 🟢 Normal | 0.000 |  |
| 2026-12-23 07:02:55 | Hanwella (Kelani Ganga) | 1.12 | 🟢 Normal | 0.000 |  |
| 2026-12-23 07:03:24 | Deraniyagala (Kelani Ganga) | 0.44 | 🟢 Normal | 0.000 |  |
| 2026-12-23 07:06:14 | Ellagawa (Kalu Ganga) | 4.50 | 🟢 Normal | 0.000 |  |
| 2026-12-23 07:08:37 | Padiyathalawa (Maduru Oya) | 0.87 | 🟢 Normal | 0.000 |  |
| 2026-12-23 07:13:09 | Dunamale (Aththanagalu Oya) | 1.35 | 🟢 Normal | 0.000 |  |
| 2026-12-23 07:02:40 | Thaldena (Mahaweli Ganga) | 0.70 | 🟢 Normal | 0.000 |  |
| 2026-12-23 07:03:49 | Katharagama (Menik Ganga) | 0.42 | 🟢 Normal | 0.000 |  |
| 2026-12-23 07:04:43 | Badalgama (Maha Oya) | 2.40 | 🟢 Normal | 0.000 |  |
| 2026-12-23 07:15:31 | Holombuwa (Kelani Ganga) | 0.50 | 🟢 Normal | 0.000 |  |
| 2026-12-23 07:05:42 | Rathnapura (Kalu Ganga) | 1.02 | 🟢 Normal | 0.000 |  |
| 2026-12-23 07:08:28 | Urawa (Nilwala Ganga) | 0.80 | 🟢 Normal | 0.000 |  |
| 2026-12-23 07:02:48 | Kuda Oya (Kirindi Oya) | 1.44 | 🟢 Normal | 0.000 |  |
| 2026-12-23 07:01:50 | Thanthirimale (Malwathu Oya) | 1.37 | 🟢 Normal | -0.001 |  |
| 2026-12-23 07:10:42 | Baddegama (Gin Ganga) | 1.57 | 🟢 Normal | -0.009 |  |
| 2026-12-23 07:06:48 | Siyambalanduwa (Heda Oya) | 0.74 | 🟢 Normal | -0.010 |  |
| 2026-12-23 07:01:22 | Wellawaya (Kirindi Oya) | 1.31 | 🟢 Normal | -0.010 |  |
| 2026-12-23 07:01:38 | Moragaswewa (Deduru Oya) | 1.10 | 🟢 Normal | -0.010 |  |
| 2026-12-23 07:11:04 | Manampitiya (Mahaweli Ganga) | 1.83 | 🟢 Normal | -0.018 |  |
| 2026-12-23 07:04:31 | Peradeniya (Mahaweli Ganga) | 2.00 | 🟢 Normal | -0.019 |  |
| 2026-12-23 07:06:55 | Thawalama (Gin Ganga) | 1.55 | 🟢 Normal | -0.027 |  |
| 2026-12-23 07:18:44 | Kithulgala (Kelani Ganga) | 1.57 | 🟢 Normal | -0.029 |  |
| 2026-12-23 07:04:48 | Glencourse (Kelani Ganga) | 9.30 | 🟢 Normal | -0.039 |  |
| 2026-12-23 07:03:12 | Nagalagam Street (Kelani Ganga) | 0.21 | 🟢 Normal | -0.066 |  |
| 2026-12-23 07:02:37 | Weraganthota (Mahaweli Ganga) | -1.36 | 🟢 Normal | -0.107 |  |

## River Water Level Charts by Station

### Panadugama (Nilwala Ganga)

![Panadugama](images/stations/panadugama.png)

### Kalawellawa (Millakanda) (Kalu Ganga)

![Kalawellawa (Millakanda)](images/stations/kalawellawa-(millakanda).png)

### Putupaula (Kalu Ganga)

![Putupaula](images/stations/putupaula.png)

### Thalgahagoda (Nilwala Ganga)

![Thalgahagoda](images/stations/thalgahagoda.png)

### Nawalapitiya (Mahaweli Ganga)

![Nawalapitiya](images/stations/nawalapitiya.png)

### Moraketiya (Walawe Ganga)

![Moraketiya](images/stations/moraketiya.png)

### Giriulla (Maha Oya)

![Giriulla](images/stations/giriulla.png)

### Thanamalwila (Kirindi Oya)

![Thanamalwila](images/stations/thanamalwila.png)

### Nakkala (Kumbukkan Oya)

![Nakkala](images/stations/nakkala.png)

### Yaka Wewa (Ma Oya)

![Yaka Wewa](images/stations/yaka-wewa.png)

### Horowpothana (Yan Oya)

![Horowpothana](images/stations/horowpothana.png)

### Galgamuwa (Mee Oya)

![Galgamuwa](images/stations/galgamuwa.png)

### Magura (Kalu Ganga)

![Magura](images/stations/magura.png)

### Pitabeddara (Nilwala Ganga)

![Pitabeddara](images/stations/pitabeddara.png)

### Norwood (Kelani Ganga)

![Norwood](images/stations/norwood.png)

### Hanwella (Kelani Ganga)

![Hanwella](images/stations/hanwella.png)

### Deraniyagala (Kelani Ganga)

![Deraniyagala](images/stations/deraniyagala.png)

### Ellagawa (Kalu Ganga)

![Ellagawa](images/stations/ellagawa.png)

### Padiyathalawa (Maduru Oya)

![Padiyathalawa](images/stations/padiyathalawa.png)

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

### Rathnapura (Kalu Ganga)

![Rathnapura](images/stations/rathnapura.png)

### Urawa (Nilwala Ganga)

![Urawa](images/stations/urawa.png)

### Kuda Oya (Kirindi Oya)

![Kuda Oya](images/stations/kuda-oya.png)

### Thanthirimale (Malwathu Oya)

![Thanthirimale](images/stations/thanthirimale.png)

### Baddegama (Gin Ganga)

![Baddegama](images/stations/baddegama.png)

### Siyambalanduwa (Heda Oya)

![Siyambalanduwa](images/stations/siyambalanduwa.png)

### Wellawaya (Kirindi Oya)

![Wellawaya](images/stations/wellawaya.png)

### Moragaswewa (Deduru Oya)

![Moragaswewa](images/stations/moragaswewa.png)

### Manampitiya (Mahaweli Ganga)

![Manampitiya](images/stations/manampitiya.png)

### Peradeniya (Mahaweli Ganga)

![Peradeniya](images/stations/peradeniya.png)

### Thawalama (Gin Ganga)

![Thawalama](images/stations/thawalama.png)

### Kithulgala (Kelani Ganga)

![Kithulgala](images/stations/kithulgala.png)

### Glencourse (Kelani Ganga)

![Glencourse](images/stations/glencourse.png)

### Nagalagam Street (Kelani Ganga)

![Nagalagam Street](images/stations/nagalagam-street.png)

### Weraganthota (Mahaweli Ganga)

![Weraganthota](images/stations/weraganthota.png)

![Maintainer](https://img.shields.io/badge/maintainer-nuuuwan-red)
![MadeWith](https://img.shields.io/badge/made_with-python-blue)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)