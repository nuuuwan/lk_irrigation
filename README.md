# lk_irrigation 🇱🇰

![Status: Live](https://img.shields.io/badge/status-live-brightgreen)
![LastUpdated](https://img.shields.io/badge/last_updated-2026--12--06_15:15:17-green)

Realtime Data about *River Water Levels* in Sri Lanka, from the [Irrigation Deptartment](https://www.irrigation.gov.lk)'s [Hydrology and Disaster Management](https://www.irrigation.gov.lk/web/index.php?option=com_content&view=article&id=27&Itemid=128&lang=en) Division.

- [Complete Dataset](data/rwlds) with **335,236 measurements** from **39** stations.
- [Scrape and load logic](src/lk_irrigation/rwld/RiverWaterLevelDataLoadMixin.py)
- [Original Data source](https://www.arcgis.com/apps/dashboards/2cffe83c9ff5497d97375498bdf3ff38)

🇱🇰 River water alerts: 🟡 Thalgahagoda — Alert; 🟡 Manampitiya — Alert
Source: Sri Lanka Irrigation Department https://www.irrigation.gov.lk
Repo: https://github.com/nuuuwan/lk_irrigation
## River Water Level Map

![River Water Level Map](images/map.png)

## Latest measurements

*There were **44** measurements in the last **1 hour**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-06 15:15:17 | Urawa (Nilwala Ganga) | 1.20 | 🟢 Normal | 0.000 |  |
| 2026-12-06 15:13:22 | Urawa (Nilwala Ganga) | 1.20 | 🟢 Normal | 0.000 |  |
| 2026-12-06 15:12:13 | Thalgahagoda (Nilwala Ganga) | 1.46 | 🟡 Alert | 0.000 |  |
| 2026-12-06 15:10:41 | Norwood (Kelani Ganga) | 1.18 | 🟢 Normal | 0.100 | 🔺 Rising |
| 2026-12-06 15:10:31 | Magura (Kalu Ganga) | 2.05 | 🟢 Normal | -0.010 |  |
| 2026-12-06 15:09:51 | Horowpothana (Yan Oya) | 5.65 | 🟢 Normal | 0.101 | 🔺 Rising |
| 2026-12-06 15:08:36 | Padiyathalawa (Maduru Oya) | 3.05 | 🟢 Normal | 0.047 | 🔺 Rising |
| 2026-12-06 15:08:16 | Thalgahagoda (Nilwala Ganga) | 1.46 | 🟡 Alert | 0.000 |  |
| 2026-12-06 15:07:58 | Nakkala (Kumbukkan Oya) | 1.46 | 🟢 Normal | 0.000 |  |
| 2026-12-06 15:07:12 | Galgamuwa (Mee Oya) | 0.75 | 🟢 Normal | 72.000 | 🔺 Rising |
| 2026-12-06 15:07:11 | Galgamuwa (Mee Oya) | 0.73 | 🟢 Normal | 72.000 | 🔺 Rising |
| 2026-12-06 15:07:07 | Kithulgala (Kelani Ganga) | 1.51 | 🟢 Normal | 0.041 | 🔺 Rising |
| 2026-12-06 15:06:53 | Baddegama (Gin Ganga) | 2.14 | 🟢 Normal | 0.000 |  |
| 2026-12-06 15:06:52 | Baddegama (Gin Ganga) | 2.14 | 🟢 Normal | 0.000 |  |
| 2026-12-06 15:06:36 | Moraketiya (Walawe Ganga) | 1.73 | 🟢 Normal | 0.000 |  |
| 2026-12-06 15:06:06 | Rathnapura (Kalu Ganga) | 1.53 | 🟢 Normal | 0.000 |  |
| 2026-12-06 15:06:05 | Badalgama (Maha Oya) | 3.04 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-06 15:05:49 | Glencourse (Kelani Ganga) | 9.87 | 🟢 Normal | 0.000 |  |
| 2026-12-06 15:05:47 | Nagalagam Street (Kelani Ganga) | 0.43 | 🟢 Normal | -0.092 |  |
| 2026-12-06 15:05:34 | Kalawellawa (Millakanda) (Kalu Ganga) | 3.42 | 🟢 Normal | -0.056 |  |
| 2026-12-06 15:05:15 | Ellagawa (Kalu Ganga) | 5.10 | 🟢 Normal | 0.000 |  |
| 2026-12-06 15:05:12 | Moraketiya (Walawe Ganga) | 1.73 | 🟢 Normal | 0.000 |  |
| 2026-12-06 15:05:08 | Holombuwa (Kelani Ganga) | 0.78 | 🟢 Normal | 0.022 | 🔺 Rising |
| 2026-12-06 15:04:21 | Pitabeddara (Nilwala Ganga) | 1.36 | 🟢 Normal | -0.040 |  |
| 2026-12-06 15:04:21 | Katharagama (Menik Ganga) | -0.04 | 🟢 Normal | 0.000 |  |
| 2026-12-06 15:04:12 | Deraniyagala (Kelani Ganga) | 0.75 | 🟢 Normal | 0.146 | 🔺 Rising |
| 2026-12-06 15:04:09 | Thawalama (Gin Ganga) | 1.92 | 🟢 Normal | 0.000 |  |
| 2026-12-06 15:04:07 | Nawalapitiya (Mahaweli Ganga) | 1.40 | 🟢 Normal | 0.218 | 🔺 Rising |
| 2026-12-06 15:04:03 | Panadugama (Nilwala Ganga) | 4.50 | 🟢 Normal | -0.030 |  |
| 2026-12-06 15:03:46 | Thaldena (Mahaweli Ganga) | 1.16 | 🟢 Normal | 0.082 | 🔺 Rising |
| 2026-12-06 15:03:35 | Hanwella (Kelani Ganga) | 1.62 | 🟢 Normal | 0.000 |  |
| 2026-12-06 15:03:22 | Giriulla (Maha Oya) | 1.88 | 🟢 Normal | -0.010 |  |
| 2026-12-06 15:03:11 | Wellawaya (Kirindi Oya) | 1.12 | 🟢 Normal | 0.000 |  |
| 2026-12-06 15:03:09 | Dunamale (Aththanagalu Oya) | 1.90 | 🟢 Normal | 0.000 |  |
| 2026-12-06 15:02:26 | Siyambalanduwa (Heda Oya) | 1.01 | 🟢 Normal | 0.020 | 🔺 Rising |
| 2026-12-06 15:02:24 | Peradeniya (Mahaweli Ganga) | 4.15 | 🟢 Normal | 0.699 | 🔺 Rising |
| 2026-12-06 15:02:06 | Manampitiya (Mahaweli Ganga) | 4.16 | 🟡 Alert | -0.032 |  |
| 2026-12-06 15:01:38 | Kuda Oya (Kirindi Oya) | 1.51 | 🟢 Normal | 0.000 |  |
| 2026-12-06 15:01:27 | Weraganthota (Mahaweli Ganga) | 0.55 | 🟢 Normal | 0.152 | 🔺 Rising |
| 2026-12-06 15:01:17 | Yaka Wewa (Ma Oya) | 0.78 | 🟢 Normal | 0.000 |  |
| 2026-12-06 15:01:16 | Moragaswewa (Deduru Oya) | 4.40 | 🟢 Normal | -0.247 |  |
| 2026-12-06 15:00:34 | Kuda Oya (Kirindi Oya) | 1.51 | 🟢 Normal | 0.000 |  |
| 2026-12-06 15:00:29 | Thanthirimale (Malwathu Oya) | 2.07 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-06 14:58:50 | Moragaswewa (Deduru Oya) | 4.41 | 🟢 Normal | -0.247 |  |

## Latest by Station

*⌛ = Latest measurement is older than **24 hours**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-06 15:12:13 | Thalgahagoda (Nilwala Ganga) | 1.46 | 🟡 Alert | 0.000 |  |
| 2026-12-06 15:02:06 | Manampitiya (Mahaweli Ganga) | 4.16 | 🟡 Alert | -0.032 |  |
| 2026-12-06 15:07:12 | Galgamuwa (Mee Oya) | 0.75 | 🟢 Normal | 72.000 | 🔺 Rising |
| 2026-12-06 15:02:24 | Peradeniya (Mahaweli Ganga) | 4.15 | 🟢 Normal | 0.699 | 🔺 Rising |
| 2026-12-06 15:04:07 | Nawalapitiya (Mahaweli Ganga) | 1.40 | 🟢 Normal | 0.218 | 🔺 Rising |
| 2026-12-06 15:01:27 | Weraganthota (Mahaweli Ganga) | 0.55 | 🟢 Normal | 0.152 | 🔺 Rising |
| 2026-12-06 15:04:12 | Deraniyagala (Kelani Ganga) | 0.75 | 🟢 Normal | 0.146 | 🔺 Rising |
| 2026-12-06 15:09:51 | Horowpothana (Yan Oya) | 5.65 | 🟢 Normal | 0.101 | 🔺 Rising |
| 2026-12-06 15:10:41 | Norwood (Kelani Ganga) | 1.18 | 🟢 Normal | 0.100 | 🔺 Rising |
| 2026-12-06 15:03:46 | Thaldena (Mahaweli Ganga) | 1.16 | 🟢 Normal | 0.082 | 🔺 Rising |
| 2026-12-06 14:03:17 | Putupaula (Kalu Ganga) | 0.90 | 🟢 Normal | 0.071 | 🔺 Rising |
| 2026-12-06 15:08:36 | Padiyathalawa (Maduru Oya) | 3.05 | 🟢 Normal | 0.047 | 🔺 Rising |
| 2026-12-06 15:07:07 | Kithulgala (Kelani Ganga) | 1.51 | 🟢 Normal | 0.041 | 🔺 Rising |
| 2026-12-06 15:05:08 | Holombuwa (Kelani Ganga) | 0.78 | 🟢 Normal | 0.022 | 🔺 Rising |
| 2026-12-06 15:02:26 | Siyambalanduwa (Heda Oya) | 1.01 | 🟢 Normal | 0.020 | 🔺 Rising |
| 2026-12-06 15:00:29 | Thanthirimale (Malwathu Oya) | 2.07 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-06 15:06:05 | Badalgama (Maha Oya) | 3.04 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-06 15:03:11 | Wellawaya (Kirindi Oya) | 1.12 | 🟢 Normal | 0.000 |  |
| 2026-12-06 15:07:58 | Nakkala (Kumbukkan Oya) | 1.46 | 🟢 Normal | 0.000 |  |
| 2026-12-06 15:01:17 | Yaka Wewa (Ma Oya) | 0.78 | 🟢 Normal | 0.000 |  |
| 2026-12-06 15:03:35 | Hanwella (Kelani Ganga) | 1.62 | 🟢 Normal | 0.000 |  |
| 2026-12-06 15:05:15 | Ellagawa (Kalu Ganga) | 5.10 | 🟢 Normal | 0.000 |  |
| 2026-12-06 15:06:53 | Baddegama (Gin Ganga) | 2.14 | 🟢 Normal | 0.000 |  |
| 2026-12-06 15:05:49 | Glencourse (Kelani Ganga) | 9.87 | 🟢 Normal | 0.000 |  |
| 2026-12-06 15:06:36 | Moraketiya (Walawe Ganga) | 1.73 | 🟢 Normal | 0.000 |  |
| 2026-12-06 15:03:09 | Dunamale (Aththanagalu Oya) | 1.90 | 🟢 Normal | 0.000 |  |
| 2026-12-06 15:04:21 | Katharagama (Menik Ganga) | -0.04 | 🟢 Normal | 0.000 |  |
| 2026-12-06 15:06:06 | Rathnapura (Kalu Ganga) | 1.53 | 🟢 Normal | 0.000 |  |
| 2026-12-06 15:04:09 | Thawalama (Gin Ganga) | 1.92 | 🟢 Normal | 0.000 |  |
| 2026-12-06 15:15:17 | Urawa (Nilwala Ganga) | 1.20 | 🟢 Normal | 0.000 |  |
| 2026-12-06 15:01:38 | Kuda Oya (Kirindi Oya) | 1.51 | 🟢 Normal | 0.000 |  |
| 2026-12-06 14:04:59 | Thanamalwila (Kirindi Oya) | 1.10 | 🟢 Normal | 0.000 |  |
| 2026-12-06 15:10:31 | Magura (Kalu Ganga) | 2.05 | 🟢 Normal | -0.010 |  |
| 2026-12-06 15:03:22 | Giriulla (Maha Oya) | 1.88 | 🟢 Normal | -0.010 |  |
| 2026-12-06 15:04:03 | Panadugama (Nilwala Ganga) | 4.50 | 🟢 Normal | -0.030 |  |
| 2026-12-06 15:04:21 | Pitabeddara (Nilwala Ganga) | 1.36 | 🟢 Normal | -0.040 |  |
| 2026-12-06 15:05:34 | Kalawellawa (Millakanda) (Kalu Ganga) | 3.42 | 🟢 Normal | -0.056 |  |
| 2026-12-06 15:05:47 | Nagalagam Street (Kelani Ganga) | 0.43 | 🟢 Normal | -0.092 |  |
| 2026-12-06 15:01:16 | Moragaswewa (Deduru Oya) | 4.40 | 🟢 Normal | -0.247 |  |

## River Water Level Charts by Station

### Thalgahagoda (Nilwala Ganga)

![Thalgahagoda](images/stations/thalgahagoda.png)

### Manampitiya (Mahaweli Ganga)

![Manampitiya](images/stations/manampitiya.png)

### Galgamuwa (Mee Oya)

![Galgamuwa](images/stations/galgamuwa.png)

### Peradeniya (Mahaweli Ganga)

![Peradeniya](images/stations/peradeniya.png)

### Nawalapitiya (Mahaweli Ganga)

![Nawalapitiya](images/stations/nawalapitiya.png)

### Weraganthota (Mahaweli Ganga)

![Weraganthota](images/stations/weraganthota.png)

### Deraniyagala (Kelani Ganga)

![Deraniyagala](images/stations/deraniyagala.png)

### Horowpothana (Yan Oya)

![Horowpothana](images/stations/horowpothana.png)

### Norwood (Kelani Ganga)

![Norwood](images/stations/norwood.png)

### Thaldena (Mahaweli Ganga)

![Thaldena](images/stations/thaldena.png)

### Putupaula (Kalu Ganga)

![Putupaula](images/stations/putupaula.png)

### Padiyathalawa (Maduru Oya)

![Padiyathalawa](images/stations/padiyathalawa.png)

### Kithulgala (Kelani Ganga)

![Kithulgala](images/stations/kithulgala.png)

### Holombuwa (Kelani Ganga)

![Holombuwa](images/stations/holombuwa.png)

### Siyambalanduwa (Heda Oya)

![Siyambalanduwa](images/stations/siyambalanduwa.png)

### Thanthirimale (Malwathu Oya)

![Thanthirimale](images/stations/thanthirimale.png)

### Badalgama (Maha Oya)

![Badalgama](images/stations/badalgama.png)

### Wellawaya (Kirindi Oya)

![Wellawaya](images/stations/wellawaya.png)

### Nakkala (Kumbukkan Oya)

![Nakkala](images/stations/nakkala.png)

### Yaka Wewa (Ma Oya)

![Yaka Wewa](images/stations/yaka-wewa.png)

### Hanwella (Kelani Ganga)

![Hanwella](images/stations/hanwella.png)

### Ellagawa (Kalu Ganga)

![Ellagawa](images/stations/ellagawa.png)

### Baddegama (Gin Ganga)

![Baddegama](images/stations/baddegama.png)

### Glencourse (Kelani Ganga)

![Glencourse](images/stations/glencourse.png)

### Moraketiya (Walawe Ganga)

![Moraketiya](images/stations/moraketiya.png)

### Dunamale (Aththanagalu Oya)

![Dunamale](images/stations/dunamale.png)

### Katharagama (Menik Ganga)

![Katharagama](images/stations/katharagama.png)

### Rathnapura (Kalu Ganga)

![Rathnapura](images/stations/rathnapura.png)

### Thawalama (Gin Ganga)

![Thawalama](images/stations/thawalama.png)

### Urawa (Nilwala Ganga)

![Urawa](images/stations/urawa.png)

### Kuda Oya (Kirindi Oya)

![Kuda Oya](images/stations/kuda-oya.png)

### Thanamalwila (Kirindi Oya)

![Thanamalwila](images/stations/thanamalwila.png)

### Magura (Kalu Ganga)

![Magura](images/stations/magura.png)

### Giriulla (Maha Oya)

![Giriulla](images/stations/giriulla.png)

### Panadugama (Nilwala Ganga)

![Panadugama](images/stations/panadugama.png)

### Pitabeddara (Nilwala Ganga)

![Pitabeddara](images/stations/pitabeddara.png)

### Kalawellawa (Millakanda) (Kalu Ganga)

![Kalawellawa (Millakanda)](images/stations/kalawellawa-(millakanda).png)

### Nagalagam Street (Kelani Ganga)

![Nagalagam Street](images/stations/nagalagam-street.png)

### Moragaswewa (Deduru Oya)

![Moragaswewa](images/stations/moragaswewa.png)

![Maintainer](https://img.shields.io/badge/maintainer-nuuuwan-red)
![MadeWith](https://img.shields.io/badge/made_with-python-blue)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)