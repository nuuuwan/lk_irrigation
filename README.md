# lk_irrigation 🇱🇰

![Status: Live](https://img.shields.io/badge/status-live-brightgreen)
![LastUpdated](https://img.shields.io/badge/last_updated-2026--12--19_07:27:37-green)

Realtime Data about *River Water Levels* in Sri Lanka, from the [Irrigation Deptartment](https://www.irrigation.gov.lk)'s [Hydrology and Disaster Management](https://www.irrigation.gov.lk/web/index.php?option=com_content&view=article&id=27&Itemid=128&lang=en) Division.

- [Complete Dataset](data/rwlds) with **346,568 measurements** from **39** stations.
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
| 2026-12-19 07:27:37 | Pitabeddara (Nilwala Ganga) | 1.12 | 🟢 Normal | 0.029 | 🔺 Rising |
| 2026-12-19 07:23:50 | Baddegama (Gin Ganga) | 1.00 | 🟢 Normal | -0.008 |  |
| 2026-12-19 07:22:18 | Horowpothana (Yan Oya) | 2.23 | 🟢 Normal | 0.000 |  |
| 2026-12-19 07:16:55 | Dunamale (Aththanagalu Oya) | 1.26 | 🟢 Normal | -0.065 |  |
| 2026-12-19 07:14:13 | Thawalama (Gin Ganga) | 1.49 | 🟢 Normal | -0.018 |  |
| 2026-12-19 07:09:19 | Moraketiya (Walawe Ganga) | 1.75 | 🟢 Normal | 0.027 | 🔺 Rising |
| 2026-12-19 07:07:19 | Thaldena (Mahaweli Ganga) | 0.94 | 🟢 Normal | 0.029 | 🔺 Rising |
| 2026-12-19 07:06:50 | Holombuwa (Kelani Ganga) | 0.61 | 🟢 Normal | -0.010 |  |
| 2026-12-19 07:06:49 | Thalgahagoda (Nilwala Ganga) | 0.55 | 🟢 Normal | 0.020 | 🔺 Rising |
| 2026-12-19 07:06:35 | Kalawellawa (Millakanda) (Kalu Ganga) | 2.32 | 🟢 Normal | -0.028 |  |
| 2026-12-19 07:06:11 | Ellagawa (Kalu Ganga) | 4.82 | 🟢 Normal | -0.028 |  |
| 2026-12-19 07:05:37 | Glencourse (Kelani Ganga) | 9.80 | 🟢 Normal | -0.059 |  |
| 2026-12-19 07:05:36 | Katharagama (Menik Ganga) | 0.48 | 🟢 Normal | 0.000 |  |
| 2026-12-19 07:05:20 | Urawa (Nilwala Ganga) | 1.16 | 🟢 Normal | 0.139 | 🔺 Rising |
| 2026-12-19 07:05:14 | Deraniyagala (Kelani Ganga) | 0.60 | 🟢 Normal | 0.000 |  |
| 2026-12-19 07:05:10 | Rathnapura (Kalu Ganga) | 1.26 | 🟢 Normal | 0.000 |  |
| 2026-12-19 07:05:04 | Putupaula (Kalu Ganga) | 0.54 | 🟢 Normal | -0.010 |  |
| 2026-12-19 07:04:58 | Panadugama (Nilwala Ganga) | 3.22 | 🟢 Normal | 0.041 | 🔺 Rising |
| 2026-12-19 07:04:48 | Nagalagam Street (Kelani Ganga) | 0.46 | 🟢 Normal | 0.015 | 🔺 Rising |
| 2026-12-19 07:04:29 | Galgamuwa (Mee Oya) | 0.35 | 🟢 Normal | 0.000 |  |
| 2026-12-19 07:03:54 | Yaka Wewa (Ma Oya) | 0.58 | 🟢 Normal | 1.565 | 🔺 Rising |
| 2026-12-19 07:03:31 | Yaka Wewa (Ma Oya) | 0.57 | 🟢 Normal | 1.565 | 🔺 Rising |
| 2026-12-19 07:03:22 | Badalgama (Maha Oya) | 2.65 | 🟢 Normal | 0.000 |  |
| 2026-12-19 07:03:17 | Giriulla (Maha Oya) | 1.42 | 🟢 Normal | 0.000 |  |
| 2026-12-19 07:03:16 | Moragaswewa (Deduru Oya) | 1.04 | 🟢 Normal | 0.000 |  |
| 2026-12-19 07:03:06 | Hanwella (Kelani Ganga) | 1.52 | 🟢 Normal | -0.020 |  |
| 2026-12-19 07:02:53 | Thanthirimale (Malwathu Oya) | 2.06 | 🟢 Normal | -0.001 |  |
| 2026-12-19 07:02:52 | Norwood (Kelani Ganga) | 0.75 | 🟢 Normal | 0.000 |  |
| 2026-12-19 07:02:51 | Thanamalwila (Kirindi Oya) | 1.02 | 🟢 Normal | 0.000 |  |
| 2026-12-19 07:02:48 | Nakkala (Kumbukkan Oya) | 1.24 | 🟢 Normal | 0.078 | 🔺 Rising |
| 2026-12-19 07:02:23 | Wellawaya (Kirindi Oya) | 1.00 | 🟢 Normal | 0.000 |  |
| 2026-12-19 07:02:06 | Kithulgala (Kelani Ganga) | 2.04 | 🟢 Normal | 0.490 | 🔺 Rising |
| 2026-12-19 07:01:59 | Weraganthota (Mahaweli Ganga) | -1.24 | 🟢 Normal | -0.122 |  |
| 2026-12-19 07:01:58 | Nawalapitiya (Mahaweli Ganga) | 1.10 | 🟢 Normal | -0.010 |  |
| 2026-12-19 07:01:57 | Peradeniya (Mahaweli Ganga) | 2.45 | 🟢 Normal | -0.046 |  |
| 2026-12-19 07:01:55 | Siyambalanduwa (Heda Oya) | 0.95 | 🟢 Normal | -0.020 |  |
| 2026-12-19 07:01:43 | Magura (Kalu Ganga) | 1.30 | 🟢 Normal | 0.000 |  |
| 2026-12-19 07:01:33 | Manampitiya (Mahaweli Ganga) | 2.53 | 🟢 Normal | 0.010 | 🔺 Rising |

## Latest by Station

*⌛ = Latest measurement is older than **24 hours**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-19 07:03:54 | Yaka Wewa (Ma Oya) | 0.58 | 🟢 Normal | 1.565 | 🔺 Rising |
| 2026-12-19 07:02:06 | Kithulgala (Kelani Ganga) | 2.04 | 🟢 Normal | 0.490 | 🔺 Rising |
| 2026-12-19 07:05:20 | Urawa (Nilwala Ganga) | 1.16 | 🟢 Normal | 0.139 | 🔺 Rising |
| 2026-12-19 07:02:48 | Nakkala (Kumbukkan Oya) | 1.24 | 🟢 Normal | 0.078 | 🔺 Rising |
| 2026-12-19 07:04:58 | Panadugama (Nilwala Ganga) | 3.22 | 🟢 Normal | 0.041 | 🔺 Rising |
| 2026-12-19 07:07:19 | Thaldena (Mahaweli Ganga) | 0.94 | 🟢 Normal | 0.029 | 🔺 Rising |
| 2026-12-19 07:27:37 | Pitabeddara (Nilwala Ganga) | 1.12 | 🟢 Normal | 0.029 | 🔺 Rising |
| 2026-12-19 07:09:19 | Moraketiya (Walawe Ganga) | 1.75 | 🟢 Normal | 0.027 | 🔺 Rising |
| 2026-12-19 07:06:49 | Thalgahagoda (Nilwala Ganga) | 0.55 | 🟢 Normal | 0.020 | 🔺 Rising |
| 2026-12-19 07:04:48 | Nagalagam Street (Kelani Ganga) | 0.46 | 🟢 Normal | 0.015 | 🔺 Rising |
| 2026-12-19 07:01:33 | Manampitiya (Mahaweli Ganga) | 2.53 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-19 07:02:23 | Wellawaya (Kirindi Oya) | 1.00 | 🟢 Normal | 0.000 |  |
| 2026-12-19 07:03:16 | Moragaswewa (Deduru Oya) | 1.04 | 🟢 Normal | 0.000 |  |
| 2026-12-19 07:03:17 | Giriulla (Maha Oya) | 1.42 | 🟢 Normal | 0.000 |  |
| 2026-12-19 07:22:18 | Horowpothana (Yan Oya) | 2.23 | 🟢 Normal | 0.000 |  |
| 2026-12-19 07:04:29 | Galgamuwa (Mee Oya) | 0.35 | 🟢 Normal | 0.000 |  |
| 2026-12-19 07:01:43 | Magura (Kalu Ganga) | 1.30 | 🟢 Normal | 0.000 |  |
| 2026-12-19 07:02:52 | Norwood (Kelani Ganga) | 0.75 | 🟢 Normal | 0.000 |  |
| 2026-12-19 07:05:14 | Deraniyagala (Kelani Ganga) | 0.60 | 🟢 Normal | 0.000 |  |
| 2026-12-19 07:05:36 | Katharagama (Menik Ganga) | 0.48 | 🟢 Normal | 0.000 |  |
| 2026-12-19 07:03:22 | Badalgama (Maha Oya) | 2.65 | 🟢 Normal | 0.000 |  |
| 2026-12-19 07:05:10 | Rathnapura (Kalu Ganga) | 1.26 | 🟢 Normal | 0.000 |  |
| 2026-12-19 07:02:51 | Thanamalwila (Kirindi Oya) | 1.02 | 🟢 Normal | 0.000 |  |
| 2026-12-19 07:02:53 | Thanthirimale (Malwathu Oya) | 2.06 | 🟢 Normal | -0.001 |  |
| 2026-12-19 07:23:50 | Baddegama (Gin Ganga) | 1.00 | 🟢 Normal | -0.008 |  |
| 2026-12-19 06:05:10 | Padiyathalawa (Maduru Oya) | 0.93 | 🟢 Normal | -0.010 |  |
| 2026-12-19 07:05:04 | Putupaula (Kalu Ganga) | 0.54 | 🟢 Normal | -0.010 |  |
| 2026-12-19 07:01:58 | Nawalapitiya (Mahaweli Ganga) | 1.10 | 🟢 Normal | -0.010 |  |
| 2026-12-19 07:06:50 | Holombuwa (Kelani Ganga) | 0.61 | 🟢 Normal | -0.010 |  |
| 2026-12-19 06:05:41 | Kuda Oya (Kirindi Oya) | 1.54 | 🟢 Normal | -0.011 |  |
| 2026-12-19 07:14:13 | Thawalama (Gin Ganga) | 1.49 | 🟢 Normal | -0.018 |  |
| 2026-12-19 07:03:06 | Hanwella (Kelani Ganga) | 1.52 | 🟢 Normal | -0.020 |  |
| 2026-12-19 07:01:55 | Siyambalanduwa (Heda Oya) | 0.95 | 🟢 Normal | -0.020 |  |
| 2026-12-19 07:06:11 | Ellagawa (Kalu Ganga) | 4.82 | 🟢 Normal | -0.028 |  |
| 2026-12-19 07:06:35 | Kalawellawa (Millakanda) (Kalu Ganga) | 2.32 | 🟢 Normal | -0.028 |  |
| 2026-12-19 07:01:57 | Peradeniya (Mahaweli Ganga) | 2.45 | 🟢 Normal | -0.046 |  |
| 2026-12-19 07:05:37 | Glencourse (Kelani Ganga) | 9.80 | 🟢 Normal | -0.059 |  |
| 2026-12-19 07:16:55 | Dunamale (Aththanagalu Oya) | 1.26 | 🟢 Normal | -0.065 |  |
| 2026-12-19 07:01:59 | Weraganthota (Mahaweli Ganga) | -1.24 | 🟢 Normal | -0.122 |  |

## River Water Level Charts by Station

### Yaka Wewa (Ma Oya)

![Yaka Wewa](images/stations/yaka-wewa.png)

### Kithulgala (Kelani Ganga)

![Kithulgala](images/stations/kithulgala.png)

### Urawa (Nilwala Ganga)

![Urawa](images/stations/urawa.png)

### Nakkala (Kumbukkan Oya)

![Nakkala](images/stations/nakkala.png)

### Panadugama (Nilwala Ganga)

![Panadugama](images/stations/panadugama.png)

### Thaldena (Mahaweli Ganga)

![Thaldena](images/stations/thaldena.png)

### Pitabeddara (Nilwala Ganga)

![Pitabeddara](images/stations/pitabeddara.png)

### Moraketiya (Walawe Ganga)

![Moraketiya](images/stations/moraketiya.png)

### Thalgahagoda (Nilwala Ganga)

![Thalgahagoda](images/stations/thalgahagoda.png)

### Nagalagam Street (Kelani Ganga)

![Nagalagam Street](images/stations/nagalagam-street.png)

### Manampitiya (Mahaweli Ganga)

![Manampitiya](images/stations/manampitiya.png)

### Wellawaya (Kirindi Oya)

![Wellawaya](images/stations/wellawaya.png)

### Moragaswewa (Deduru Oya)

![Moragaswewa](images/stations/moragaswewa.png)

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

### Deraniyagala (Kelani Ganga)

![Deraniyagala](images/stations/deraniyagala.png)

### Katharagama (Menik Ganga)

![Katharagama](images/stations/katharagama.png)

### Badalgama (Maha Oya)

![Badalgama](images/stations/badalgama.png)

### Rathnapura (Kalu Ganga)

![Rathnapura](images/stations/rathnapura.png)

### Thanamalwila (Kirindi Oya)

![Thanamalwila](images/stations/thanamalwila.png)

### Thanthirimale (Malwathu Oya)

![Thanthirimale](images/stations/thanthirimale.png)

### Baddegama (Gin Ganga)

![Baddegama](images/stations/baddegama.png)

### Padiyathalawa (Maduru Oya)

![Padiyathalawa](images/stations/padiyathalawa.png)

### Putupaula (Kalu Ganga)

![Putupaula](images/stations/putupaula.png)

### Nawalapitiya (Mahaweli Ganga)

![Nawalapitiya](images/stations/nawalapitiya.png)

### Holombuwa (Kelani Ganga)

![Holombuwa](images/stations/holombuwa.png)

### Kuda Oya (Kirindi Oya)

![Kuda Oya](images/stations/kuda-oya.png)

### Thawalama (Gin Ganga)

![Thawalama](images/stations/thawalama.png)

### Hanwella (Kelani Ganga)

![Hanwella](images/stations/hanwella.png)

### Siyambalanduwa (Heda Oya)

![Siyambalanduwa](images/stations/siyambalanduwa.png)

### Ellagawa (Kalu Ganga)

![Ellagawa](images/stations/ellagawa.png)

### Kalawellawa (Millakanda) (Kalu Ganga)

![Kalawellawa (Millakanda)](images/stations/kalawellawa-(millakanda).png)

### Peradeniya (Mahaweli Ganga)

![Peradeniya](images/stations/peradeniya.png)

### Glencourse (Kelani Ganga)

![Glencourse](images/stations/glencourse.png)

### Dunamale (Aththanagalu Oya)

![Dunamale](images/stations/dunamale.png)

### Weraganthota (Mahaweli Ganga)

![Weraganthota](images/stations/weraganthota.png)

![Maintainer](https://img.shields.io/badge/maintainer-nuuuwan-red)
![MadeWith](https://img.shields.io/badge/made_with-python-blue)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)