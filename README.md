# lk_irrigation 🇱🇰

![Status: Live](https://img.shields.io/badge/status-live-brightgreen)
![LastUpdated](https://img.shields.io/badge/last_updated-2026--12--23_06:14:27-green)

Realtime Data about *River Water Levels* in Sri Lanka, from the [Irrigation Deptartment](https://www.irrigation.gov.lk)'s [Hydrology and Disaster Management](https://www.irrigation.gov.lk/web/index.php?option=com_content&view=article&id=27&Itemid=128&lang=en) Division.

- [Complete Dataset](data/rwlds) with **350,104 measurements** from **39** stations.
- [Scrape and load logic](src/lk_irrigation/rwld/RiverWaterLevelDataLoadMixin.py)
- [Original Data source](https://www.arcgis.com/apps/dashboards/2cffe83c9ff5497d97375498bdf3ff38)

🇱🇰 River water alerts: 🟠 Pitabeddara — Minor Flood
Source: Sri Lanka Irrigation Department https://www.irrigation.gov.lk
Repo: https://github.com/nuuuwan/lk_irrigation
## River Water Level Map

![River Water Level Map](images/map.png)

## Latest measurements

*There were **37** measurements in the last **1 hour**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-23 06:14:27 | Thawalama (Gin Ganga) | 1.57 | 🟢 Normal | -0.029 |  |
| 2026-12-23 06:11:39 | Thalgahagoda (Nilwala Ganga) | 0.69 | 🟢 Normal | 0.170 | 🔺 Rising |
| 2026-12-23 06:09:37 | Urawa (Nilwala Ganga) | 0.80 | 🟢 Normal | -0.009 |  |
| 2026-12-23 06:09:33 | Panadugama (Nilwala Ganga) | 3.15 | 🟢 Normal | 0.121 | 🔺 Rising |
| 2026-12-23 06:07:35 | Nagalagam Street (Kelani Ganga) | 0.27 | 🟢 Normal | -0.084 |  |
| 2026-12-23 06:07:28 | Hanwella (Kelani Ganga) | 1.12 | 🟢 Normal | 0.039 | 🔺 Rising |
| 2026-12-23 06:07:26 | Horowpothana (Yan Oya) | 2.32 | 🟢 Normal | 0.000 |  |
| 2026-12-23 06:07:13 | Rathnapura (Kalu Ganga) | 1.02 | 🟢 Normal | 0.000 |  |
| 2026-12-23 06:06:40 | Weraganthota (Mahaweli Ganga) | -1.26 | 🟢 Normal | 0.031 | 🔺 Rising |
| 2026-12-23 06:06:15 | Yaka Wewa (Ma Oya) | 0.56 | 🟢 Normal | 0.000 |  |
| 2026-12-23 06:06:13 | Holombuwa (Kelani Ganga) | 0.50 | 🟢 Normal | 0.000 |  |
| 2026-12-23 06:05:34 | Thanamalwila (Kirindi Oya) | 1.27 | 🟢 Normal | 0.009 | 🔺 Rising |
| 2026-12-23 06:05:22 | Ellagawa (Kalu Ganga) | 4.50 | 🟢 Normal | 0.019 | 🔺 Rising |
| 2026-12-23 06:04:19 | Kalawellawa (Millakanda) (Kalu Ganga) | 2.36 | 🟢 Normal | 0.446 | 🔺 Rising |
| 2026-12-23 06:04:13 | Thaldena (Mahaweli Ganga) | 0.70 | 🟢 Normal | 0.000 |  |
| 2026-12-23 06:04:13 | Siyambalanduwa (Heda Oya) | 0.75 | 🟢 Normal | 0.000 |  |
| 2026-12-23 06:04:06 | Moraketiya (Walawe Ganga) | 1.68 | 🟢 Normal | 0.019 | 🔺 Rising |
| 2026-12-23 06:03:58 | Deraniyagala (Kelani Ganga) | 0.44 | 🟢 Normal | 0.000 |  |
| 2026-12-23 06:03:54 | Norwood (Kelani Ganga) | 0.68 | 🟢 Normal | 0.000 |  |
| 2026-12-23 06:03:37 | Magura (Kalu Ganga) | 1.12 | 🟢 Normal | -0.002 |  |
| 2026-12-23 06:03:19 | Manampitiya (Mahaweli Ganga) | 1.85 | 🟢 Normal | 0.000 |  |
| 2026-12-23 06:03:07 | Glencourse (Kelani Ganga) | 9.34 | 🟢 Normal | -0.070 |  |
| 2026-12-23 06:02:52 | Peradeniya (Mahaweli Ganga) | 2.02 | 🟢 Normal | -0.010 |  |
| 2026-12-23 06:02:39 | Nawalapitiya (Mahaweli Ganga) | 0.99 | 🟢 Normal | 0.000 |  |
| 2026-12-23 06:02:28 | Padiyathalawa (Maduru Oya) | 0.87 | 🟢 Normal | -0.010 |  |
| 2026-12-23 06:02:24 | Baddegama (Gin Ganga) | 1.58 | 🟢 Normal | 0.000 |  |
| 2026-12-23 06:02:09 | Katharagama (Menik Ganga) | 0.42 | 🟢 Normal | 0.000 |  |
| 2026-12-23 06:02:09 | Badalgama (Maha Oya) | 2.40 | 🟢 Normal | 0.000 |  |
| 2026-12-23 06:01:56 | Giriulla (Maha Oya) | 1.20 | 🟢 Normal | 0.000 |  |
| 2026-12-23 06:01:55 | Putupaula (Kalu Ganga) | 0.36 | 🟢 Normal | -0.024 |  |
| 2026-12-23 06:01:46 | Moragaswewa (Deduru Oya) | 1.11 | 🟢 Normal | 0.000 |  |
| 2026-12-23 06:01:22 | Kuda Oya (Kirindi Oya) | 1.44 | 🟢 Normal | -0.012 |  |
| 2026-12-23 06:00:53 | Nakkala (Kumbukkan Oya) | 1.06 | 🟢 Normal | 0.000 |  |
| 2026-12-23 06:00:17 | Wellawaya (Kirindi Oya) | 1.32 | 🟢 Normal | -0.011 |  |
| 2026-12-23 05:54:52 | Nakkala (Kumbukkan Oya) | 1.06 | 🟢 Normal | 0.000 |  |
| 2026-12-23 05:54:01 | Thalgahagoda (Nilwala Ganga) | 0.64 | 🟢 Normal | 0.170 | 🔺 Rising |
| 2026-12-23 05:44:08 | Kalawellawa (Millakanda) (Kalu Ganga) | 2.21 | 🟢 Normal | 0.446 | 🔺 Rising |

## Latest by Station

*⌛ = Latest measurement is older than **24 hours**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-23 05:19:15 | Pitabeddara (Nilwala Ganga) | 5.10 | 🟠 Minor Flood | 0.980 | 🔺 Rising |
| 2026-12-23 06:04:19 | Kalawellawa (Millakanda) (Kalu Ganga) | 2.36 | 🟢 Normal | 0.446 | 🔺 Rising |
| 2026-12-23 06:11:39 | Thalgahagoda (Nilwala Ganga) | 0.69 | 🟢 Normal | 0.170 | 🔺 Rising |
| 2026-12-23 06:09:33 | Panadugama (Nilwala Ganga) | 3.15 | 🟢 Normal | 0.121 | 🔺 Rising |
| 2026-12-23 06:07:28 | Hanwella (Kelani Ganga) | 1.12 | 🟢 Normal | 0.039 | 🔺 Rising |
| 2026-12-23 06:06:40 | Weraganthota (Mahaweli Ganga) | -1.26 | 🟢 Normal | 0.031 | 🔺 Rising |
| 2026-12-23 06:04:06 | Moraketiya (Walawe Ganga) | 1.68 | 🟢 Normal | 0.019 | 🔺 Rising |
| 2026-12-23 06:05:22 | Ellagawa (Kalu Ganga) | 4.50 | 🟢 Normal | 0.019 | 🔺 Rising |
| 2026-12-23 06:05:34 | Thanamalwila (Kirindi Oya) | 1.27 | 🟢 Normal | 0.009 | 🔺 Rising |
| 2026-12-23 05:10:40 | Dunamale (Aththanagalu Oya) | 1.36 | 🟢 Normal | 0.009 | 🔺 Rising |
| 2026-12-23 05:07:50 | Kithulgala (Kelani Ganga) | 1.60 | 🟢 Normal | 0.000 |  |
| 2026-12-23 06:00:53 | Nakkala (Kumbukkan Oya) | 1.06 | 🟢 Normal | 0.000 |  |
| 2026-12-23 06:01:46 | Moragaswewa (Deduru Oya) | 1.11 | 🟢 Normal | 0.000 |  |
| 2026-12-23 06:02:39 | Nawalapitiya (Mahaweli Ganga) | 0.99 | 🟢 Normal | 0.000 |  |
| 2026-12-23 06:06:15 | Yaka Wewa (Ma Oya) | 0.56 | 🟢 Normal | 0.000 |  |
| 2026-12-23 06:01:56 | Giriulla (Maha Oya) | 1.20 | 🟢 Normal | 0.000 |  |
| 2026-12-23 06:07:26 | Horowpothana (Yan Oya) | 2.32 | 🟢 Normal | 0.000 |  |
| 2026-12-22 18:05:25 | Galgamuwa (Mee Oya) | 0.39 | 🟢 Normal | 0.000 |  |
| 2026-12-23 06:03:54 | Norwood (Kelani Ganga) | 0.68 | 🟢 Normal | 0.000 |  |
| 2026-12-23 06:03:58 | Deraniyagala (Kelani Ganga) | 0.44 | 🟢 Normal | 0.000 |  |
| 2026-12-23 06:02:24 | Baddegama (Gin Ganga) | 1.58 | 🟢 Normal | 0.000 |  |
| 2026-12-23 06:04:13 | Siyambalanduwa (Heda Oya) | 0.75 | 🟢 Normal | 0.000 |  |
| 2026-12-23 06:04:13 | Thaldena (Mahaweli Ganga) | 0.70 | 🟢 Normal | 0.000 |  |
| 2026-12-23 06:02:09 | Katharagama (Menik Ganga) | 0.42 | 🟢 Normal | 0.000 |  |
| 2026-12-23 06:02:09 | Badalgama (Maha Oya) | 2.40 | 🟢 Normal | 0.000 |  |
| 2026-12-23 06:06:13 | Holombuwa (Kelani Ganga) | 0.50 | 🟢 Normal | 0.000 |  |
| 2026-12-23 06:03:19 | Manampitiya (Mahaweli Ganga) | 1.85 | 🟢 Normal | 0.000 |  |
| 2026-12-23 06:07:13 | Rathnapura (Kalu Ganga) | 1.02 | 🟢 Normal | 0.000 |  |
| 2026-12-22 18:03:12 | Thanthirimale (Malwathu Oya) | 1.38 | 🟢 Normal | 0.000 |  |
| 2026-12-23 06:03:37 | Magura (Kalu Ganga) | 1.12 | 🟢 Normal | -0.002 |  |
| 2026-12-23 06:09:37 | Urawa (Nilwala Ganga) | 0.80 | 🟢 Normal | -0.009 |  |
| 2026-12-23 06:02:52 | Peradeniya (Mahaweli Ganga) | 2.02 | 🟢 Normal | -0.010 |  |
| 2026-12-23 06:02:28 | Padiyathalawa (Maduru Oya) | 0.87 | 🟢 Normal | -0.010 |  |
| 2026-12-23 06:00:17 | Wellawaya (Kirindi Oya) | 1.32 | 🟢 Normal | -0.011 |  |
| 2026-12-23 06:01:22 | Kuda Oya (Kirindi Oya) | 1.44 | 🟢 Normal | -0.012 |  |
| 2026-12-23 06:01:55 | Putupaula (Kalu Ganga) | 0.36 | 🟢 Normal | -0.024 |  |
| 2026-12-23 06:14:27 | Thawalama (Gin Ganga) | 1.57 | 🟢 Normal | -0.029 |  |
| 2026-12-23 06:03:07 | Glencourse (Kelani Ganga) | 9.34 | 🟢 Normal | -0.070 |  |
| 2026-12-23 06:07:35 | Nagalagam Street (Kelani Ganga) | 0.27 | 🟢 Normal | -0.084 |  |

## River Water Level Charts by Station

### Pitabeddara (Nilwala Ganga)

![Pitabeddara](images/stations/pitabeddara.png)

### Kalawellawa (Millakanda) (Kalu Ganga)

![Kalawellawa (Millakanda)](images/stations/kalawellawa-(millakanda).png)

### Thalgahagoda (Nilwala Ganga)

![Thalgahagoda](images/stations/thalgahagoda.png)

### Panadugama (Nilwala Ganga)

![Panadugama](images/stations/panadugama.png)

### Hanwella (Kelani Ganga)

![Hanwella](images/stations/hanwella.png)

### Weraganthota (Mahaweli Ganga)

![Weraganthota](images/stations/weraganthota.png)

### Moraketiya (Walawe Ganga)

![Moraketiya](images/stations/moraketiya.png)

### Ellagawa (Kalu Ganga)

![Ellagawa](images/stations/ellagawa.png)

### Thanamalwila (Kirindi Oya)

![Thanamalwila](images/stations/thanamalwila.png)

### Dunamale (Aththanagalu Oya)

![Dunamale](images/stations/dunamale.png)

### Kithulgala (Kelani Ganga)

![Kithulgala](images/stations/kithulgala.png)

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

### Galgamuwa (Mee Oya)

![Galgamuwa](images/stations/galgamuwa.png)

### Norwood (Kelani Ganga)

![Norwood](images/stations/norwood.png)

### Deraniyagala (Kelani Ganga)

![Deraniyagala](images/stations/deraniyagala.png)

### Baddegama (Gin Ganga)

![Baddegama](images/stations/baddegama.png)

### Siyambalanduwa (Heda Oya)

![Siyambalanduwa](images/stations/siyambalanduwa.png)

### Thaldena (Mahaweli Ganga)

![Thaldena](images/stations/thaldena.png)

### Katharagama (Menik Ganga)

![Katharagama](images/stations/katharagama.png)

### Badalgama (Maha Oya)

![Badalgama](images/stations/badalgama.png)

### Holombuwa (Kelani Ganga)

![Holombuwa](images/stations/holombuwa.png)

### Manampitiya (Mahaweli Ganga)

![Manampitiya](images/stations/manampitiya.png)

### Rathnapura (Kalu Ganga)

![Rathnapura](images/stations/rathnapura.png)

### Thanthirimale (Malwathu Oya)

![Thanthirimale](images/stations/thanthirimale.png)

### Magura (Kalu Ganga)

![Magura](images/stations/magura.png)

### Urawa (Nilwala Ganga)

![Urawa](images/stations/urawa.png)

### Peradeniya (Mahaweli Ganga)

![Peradeniya](images/stations/peradeniya.png)

### Padiyathalawa (Maduru Oya)

![Padiyathalawa](images/stations/padiyathalawa.png)

### Wellawaya (Kirindi Oya)

![Wellawaya](images/stations/wellawaya.png)

### Kuda Oya (Kirindi Oya)

![Kuda Oya](images/stations/kuda-oya.png)

### Putupaula (Kalu Ganga)

![Putupaula](images/stations/putupaula.png)

### Thawalama (Gin Ganga)

![Thawalama](images/stations/thawalama.png)

### Glencourse (Kelani Ganga)

![Glencourse](images/stations/glencourse.png)

### Nagalagam Street (Kelani Ganga)

![Nagalagam Street](images/stations/nagalagam-street.png)

![Maintainer](https://img.shields.io/badge/maintainer-nuuuwan-red)
![MadeWith](https://img.shields.io/badge/made_with-python-blue)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)