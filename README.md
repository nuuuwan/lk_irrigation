# lk_irrigation 🇱🇰

![Status: Live](https://img.shields.io/badge/status-live-brightgreen)
![LastUpdated](https://img.shields.io/badge/last_updated-2026--12--22_21:20:23-green)

Realtime Data about *River Water Levels* in Sri Lanka, from the [Irrigation Deptartment](https://www.irrigation.gov.lk)'s [Hydrology and Disaster Management](https://www.irrigation.gov.lk/web/index.php?option=com_content&view=article&id=27&Itemid=128&lang=en) Division.

- [Complete Dataset](data/rwlds) with **349,794 measurements** from **39** stations.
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
| 2026-12-22 21:20:23 | Panadugama (Nilwala Ganga) | 3.03 | 🟢 Normal | 0.000 |  |
| 2026-12-22 21:17:31 | Pitabeddara (Nilwala Ganga) | 0.95 | 🟢 Normal | 0.000 |  |
| 2026-12-22 21:08:38 | Padiyathalawa (Maduru Oya) | 0.88 | 🟢 Normal | 0.000 |  |
| 2026-12-22 21:07:51 | Urawa (Nilwala Ganga) | 0.82 | 🟢 Normal | 0.000 |  |
| 2026-12-22 21:07:26 | Kithulgala (Kelani Ganga) | 1.71 | 🟢 Normal | 0.000 |  |
| 2026-12-22 21:06:52 | Glencourse (Kelani Ganga) | 9.20 | 🟢 Normal | -0.059 |  |
| 2026-12-22 21:06:51 | Baddegama (Gin Ganga) | 1.02 | 🟢 Normal | -0.010 |  |
| 2026-12-22 21:06:45 | Panadugama (Nilwala Ganga) | 3.03 | 🟢 Normal | 0.000 |  |
| 2026-12-22 21:06:43 | Ellagawa (Kalu Ganga) | 4.52 | 🟢 Normal | 0.000 |  |
| 2026-12-22 21:05:54 | Holombuwa (Kelani Ganga) | 0.51 | 🟢 Normal | -0.009 |  |
| 2026-12-22 21:05:41 | Horowpothana (Yan Oya) | 2.26 | 🟢 Normal | 0.019 | 🔺 Rising |
| 2026-12-22 21:05:29 | Hanwella (Kelani Ganga) | 1.03 | 🟢 Normal | -0.020 |  |
| 2026-12-22 21:05:29 | Dunamale (Aththanagalu Oya) | 1.05 | 🟢 Normal | 0.021 | 🔺 Rising |
| 2026-12-22 21:05:13 | Thanamalwila (Kirindi Oya) | 1.30 | 🟢 Normal | -0.010 |  |
| 2026-12-22 21:05:13 | Norwood (Kelani Ganga) | 0.69 | 🟢 Normal | 0.000 |  |
| 2026-12-22 21:05:02 | Thalgahagoda (Nilwala Ganga) | 0.42 | 🟢 Normal | -0.059 |  |
| 2026-12-22 21:04:17 | Thaldena (Mahaweli Ganga) | 0.71 | 🟢 Normal | 0.000 |  |
| 2026-12-22 21:03:58 | Katharagama (Menik Ganga) | 0.42 | 🟢 Normal | 0.000 |  |
| 2026-12-22 21:03:46 | Kalawellawa (Millakanda) (Kalu Ganga) | 1.68 | 🟢 Normal | -0.021 |  |
| 2026-12-22 21:03:44 | Giriulla (Maha Oya) | 1.26 | 🟢 Normal | 0.000 |  |
| 2026-12-22 21:03:14 | Panadugama (Nilwala Ganga) | 3.03 | 🟢 Normal | 0.000 |  |
| 2026-12-22 21:02:58 | Deraniyagala (Kelani Ganga) | 0.50 | 🟢 Normal | -0.041 |  |
| 2026-12-22 21:02:44 | Nawalapitiya (Mahaweli Ganga) | 1.01 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-22 21:02:35 | Thawalama (Gin Ganga) | 2.10 | 🟢 Normal | 0.106 | 🔺 Rising |
| 2026-12-22 21:02:00 | Nagalagam Street (Kelani Ganga) | 0.30 | 🟢 Normal | 0.000 |  |
| 2026-12-22 21:01:51 | Yaka Wewa (Ma Oya) | 0.56 | 🟢 Normal | 0.000 |  |
| 2026-12-22 21:01:34 | Manampitiya (Mahaweli Ganga) | 2.09 | 🟢 Normal | -0.021 |  |
| 2026-12-22 21:01:30 | Kuda Oya (Kirindi Oya) | 1.42 | 🟢 Normal | 0.000 |  |
| 2026-12-22 21:01:29 | Peradeniya (Mahaweli Ganga) | 2.09 | 🟢 Normal | 0.049 | 🔺 Rising |
| 2026-12-22 21:01:18 | Putupaula (Kalu Ganga) | 0.25 | 🟢 Normal | 0.022 | 🔺 Rising |
| 2026-12-22 21:01:16 | Rathnapura (Kalu Ganga) | 1.12 | 🟢 Normal | 0.024 | 🔺 Rising |
| 2026-12-22 21:01:13 | Moraketiya (Walawe Ganga) | 1.71 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-22 21:01:10 | Panadugama (Nilwala Ganga) | 3.03 | 🟢 Normal | 0.000 |  |
| 2026-12-22 21:01:04 | Siyambalanduwa (Heda Oya) | 0.76 | 🟢 Normal | 0.000 |  |
| 2026-12-22 21:00:44 | Moragaswewa (Deduru Oya) | 1.14 | 🟢 Normal | 0.000 |  |
| 2026-12-22 21:00:08 | Wellawaya (Kirindi Oya) | 1.31 | 🟢 Normal | 0.000 |  |
| 2026-12-22 21:00:07 | Nakkala (Kumbukkan Oya) | 1.10 | 🟢 Normal | 0.000 |  |

## Latest by Station

*⌛ = Latest measurement is older than **24 hours**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-22 21:02:35 | Thawalama (Gin Ganga) | 2.10 | 🟢 Normal | 0.106 | 🔺 Rising |
| 2026-12-22 21:01:29 | Peradeniya (Mahaweli Ganga) | 2.09 | 🟢 Normal | 0.049 | 🔺 Rising |
| 2026-12-22 21:01:16 | Rathnapura (Kalu Ganga) | 1.12 | 🟢 Normal | 0.024 | 🔺 Rising |
| 2026-12-22 21:01:18 | Putupaula (Kalu Ganga) | 0.25 | 🟢 Normal | 0.022 | 🔺 Rising |
| 2026-12-22 21:05:29 | Dunamale (Aththanagalu Oya) | 1.05 | 🟢 Normal | 0.021 | 🔺 Rising |
| 2026-12-22 21:05:41 | Horowpothana (Yan Oya) | 2.26 | 🟢 Normal | 0.019 | 🔺 Rising |
| 2026-12-22 21:01:13 | Moraketiya (Walawe Ganga) | 1.71 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-22 21:02:44 | Nawalapitiya (Mahaweli Ganga) | 1.01 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-22 21:07:26 | Kithulgala (Kelani Ganga) | 1.71 | 🟢 Normal | 0.000 |  |
| 2026-12-22 21:00:08 | Wellawaya (Kirindi Oya) | 1.31 | 🟢 Normal | 0.000 |  |
| 2026-12-22 21:00:07 | Nakkala (Kumbukkan Oya) | 1.10 | 🟢 Normal | 0.000 |  |
| 2026-12-22 21:00:44 | Moragaswewa (Deduru Oya) | 1.14 | 🟢 Normal | 0.000 |  |
| 2026-12-22 21:01:51 | Yaka Wewa (Ma Oya) | 0.56 | 🟢 Normal | 0.000 |  |
| 2026-12-22 21:03:44 | Giriulla (Maha Oya) | 1.26 | 🟢 Normal | 0.000 |  |
| 2026-12-22 18:05:25 | Galgamuwa (Mee Oya) | 0.39 | 🟢 Normal | 0.000 |  |
| 2026-12-22 21:17:31 | Pitabeddara (Nilwala Ganga) | 0.95 | 🟢 Normal | 0.000 |  |
| 2026-12-22 21:05:13 | Norwood (Kelani Ganga) | 0.69 | 🟢 Normal | 0.000 |  |
| 2026-12-22 21:06:43 | Ellagawa (Kalu Ganga) | 4.52 | 🟢 Normal | 0.000 |  |
| 2026-12-22 21:20:23 | Panadugama (Nilwala Ganga) | 3.03 | 🟢 Normal | 0.000 |  |
| 2026-12-22 21:08:38 | Padiyathalawa (Maduru Oya) | 0.88 | 🟢 Normal | 0.000 |  |
| 2026-12-22 21:02:00 | Nagalagam Street (Kelani Ganga) | 0.30 | 🟢 Normal | 0.000 |  |
| 2026-12-22 21:01:04 | Siyambalanduwa (Heda Oya) | 0.76 | 🟢 Normal | 0.000 |  |
| 2026-12-22 21:04:17 | Thaldena (Mahaweli Ganga) | 0.71 | 🟢 Normal | 0.000 |  |
| 2026-12-22 21:03:58 | Katharagama (Menik Ganga) | 0.42 | 🟢 Normal | 0.000 |  |
| 2026-12-22 20:04:51 | Badalgama (Maha Oya) | 2.44 | 🟢 Normal | 0.000 |  |
| 2026-12-22 18:03:12 | Thanthirimale (Malwathu Oya) | 1.38 | 🟢 Normal | 0.000 |  |
| 2026-12-22 21:07:51 | Urawa (Nilwala Ganga) | 0.82 | 🟢 Normal | 0.000 |  |
| 2026-12-22 21:01:30 | Kuda Oya (Kirindi Oya) | 1.42 | 🟢 Normal | 0.000 |  |
| 2026-12-22 21:05:54 | Holombuwa (Kelani Ganga) | 0.51 | 🟢 Normal | -0.009 |  |
| 2026-12-22 21:05:13 | Thanamalwila (Kirindi Oya) | 1.30 | 🟢 Normal | -0.010 |  |
| 2026-12-22 21:06:51 | Baddegama (Gin Ganga) | 1.02 | 🟢 Normal | -0.010 |  |
| 2026-12-22 21:05:29 | Hanwella (Kelani Ganga) | 1.03 | 🟢 Normal | -0.020 |  |
| 2026-12-22 18:00:17 | Weraganthota (Mahaweli Ganga) | -1.64 | 🟢 Normal | -0.020 |  |
| 2026-12-22 21:01:34 | Manampitiya (Mahaweli Ganga) | 2.09 | 🟢 Normal | -0.021 |  |
| 2026-12-22 21:03:46 | Kalawellawa (Millakanda) (Kalu Ganga) | 1.68 | 🟢 Normal | -0.021 |  |
| 2026-12-22 21:02:58 | Deraniyagala (Kelani Ganga) | 0.50 | 🟢 Normal | -0.041 |  |
| 2026-12-22 19:03:04 | Magura (Kalu Ganga) | 1.10 | 🟢 Normal | -0.042 |  |
| 2026-12-22 21:06:52 | Glencourse (Kelani Ganga) | 9.20 | 🟢 Normal | -0.059 |  |
| 2026-12-22 21:05:02 | Thalgahagoda (Nilwala Ganga) | 0.42 | 🟢 Normal | -0.059 |  |

## River Water Level Charts by Station

### Thawalama (Gin Ganga)

![Thawalama](images/stations/thawalama.png)

### Peradeniya (Mahaweli Ganga)

![Peradeniya](images/stations/peradeniya.png)

### Rathnapura (Kalu Ganga)

![Rathnapura](images/stations/rathnapura.png)

### Putupaula (Kalu Ganga)

![Putupaula](images/stations/putupaula.png)

### Dunamale (Aththanagalu Oya)

![Dunamale](images/stations/dunamale.png)

### Horowpothana (Yan Oya)

![Horowpothana](images/stations/horowpothana.png)

### Moraketiya (Walawe Ganga)

![Moraketiya](images/stations/moraketiya.png)

### Nawalapitiya (Mahaweli Ganga)

![Nawalapitiya](images/stations/nawalapitiya.png)

### Kithulgala (Kelani Ganga)

![Kithulgala](images/stations/kithulgala.png)

### Wellawaya (Kirindi Oya)

![Wellawaya](images/stations/wellawaya.png)

### Nakkala (Kumbukkan Oya)

![Nakkala](images/stations/nakkala.png)

### Moragaswewa (Deduru Oya)

![Moragaswewa](images/stations/moragaswewa.png)

### Yaka Wewa (Ma Oya)

![Yaka Wewa](images/stations/yaka-wewa.png)

### Giriulla (Maha Oya)

![Giriulla](images/stations/giriulla.png)

### Galgamuwa (Mee Oya)

![Galgamuwa](images/stations/galgamuwa.png)

### Pitabeddara (Nilwala Ganga)

![Pitabeddara](images/stations/pitabeddara.png)

### Norwood (Kelani Ganga)

![Norwood](images/stations/norwood.png)

### Ellagawa (Kalu Ganga)

![Ellagawa](images/stations/ellagawa.png)

### Panadugama (Nilwala Ganga)

![Panadugama](images/stations/panadugama.png)

### Padiyathalawa (Maduru Oya)

![Padiyathalawa](images/stations/padiyathalawa.png)

### Nagalagam Street (Kelani Ganga)

![Nagalagam Street](images/stations/nagalagam-street.png)

### Siyambalanduwa (Heda Oya)

![Siyambalanduwa](images/stations/siyambalanduwa.png)

### Thaldena (Mahaweli Ganga)

![Thaldena](images/stations/thaldena.png)

### Katharagama (Menik Ganga)

![Katharagama](images/stations/katharagama.png)

### Badalgama (Maha Oya)

![Badalgama](images/stations/badalgama.png)

### Thanthirimale (Malwathu Oya)

![Thanthirimale](images/stations/thanthirimale.png)

### Urawa (Nilwala Ganga)

![Urawa](images/stations/urawa.png)

### Kuda Oya (Kirindi Oya)

![Kuda Oya](images/stations/kuda-oya.png)

### Holombuwa (Kelani Ganga)

![Holombuwa](images/stations/holombuwa.png)

### Thanamalwila (Kirindi Oya)

![Thanamalwila](images/stations/thanamalwila.png)

### Baddegama (Gin Ganga)

![Baddegama](images/stations/baddegama.png)

### Hanwella (Kelani Ganga)

![Hanwella](images/stations/hanwella.png)

### Weraganthota (Mahaweli Ganga)

![Weraganthota](images/stations/weraganthota.png)

### Manampitiya (Mahaweli Ganga)

![Manampitiya](images/stations/manampitiya.png)

### Kalawellawa (Millakanda) (Kalu Ganga)

![Kalawellawa (Millakanda)](images/stations/kalawellawa-(millakanda).png)

### Deraniyagala (Kelani Ganga)

![Deraniyagala](images/stations/deraniyagala.png)

### Magura (Kalu Ganga)

![Magura](images/stations/magura.png)

### Glencourse (Kelani Ganga)

![Glencourse](images/stations/glencourse.png)

### Thalgahagoda (Nilwala Ganga)

![Thalgahagoda](images/stations/thalgahagoda.png)

![Maintainer](https://img.shields.io/badge/maintainer-nuuuwan-red)
![MadeWith](https://img.shields.io/badge/made_with-python-blue)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)