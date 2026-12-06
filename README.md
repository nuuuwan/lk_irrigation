# lk_irrigation 🇱🇰

![Status: Live](https://img.shields.io/badge/status-live-brightgreen)
![LastUpdated](https://img.shields.io/badge/last_updated-2026--12--06_21:11:57-green)

Realtime Data about *River Water Levels* in Sri Lanka, from the [Irrigation Deptartment](https://www.irrigation.gov.lk)'s [Hydrology and Disaster Management](https://www.irrigation.gov.lk/web/index.php?option=com_content&view=article&id=27&Itemid=128&lang=en) Division.

- [Complete Dataset](data/rwlds) with **335,461 measurements** from **39** stations.
- [Scrape and load logic](src/lk_irrigation/rwld/RiverWaterLevelDataLoadMixin.py)
- [Original Data source](https://www.arcgis.com/apps/dashboards/2cffe83c9ff5497d97375498bdf3ff38)

🇱🇰 River water alerts: 🟡 Panadugama — Alert; 🟡 Thalgahagoda — Alert; 🟡 Manampitiya — Alert; 🟡 Urawa — Alert
Source: Sri Lanka Irrigation Department https://www.irrigation.gov.lk
Repo: https://github.com/nuuuwan/lk_irrigation
## River Water Level Map

![River Water Level Map](images/map.png)

## Latest measurements

*There were **36** measurements in the last **1 hour**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-06 21:11:57 | Norwood (Kelani Ganga) | 0.99 | 🟢 Normal | -0.018 |  |
| 2026-12-06 21:09:50 | Katharagama (Menik Ganga) | 0.02 | 🟢 Normal | 0.029 | 🔺 Rising |
| 2026-12-06 21:09:26 | Deraniyagala (Kelani Ganga) | 1.25 | 🟢 Normal | -0.153 |  |
| 2026-12-06 21:08:58 | Padiyathalawa (Maduru Oya) | 2.85 | 🟢 Normal | -0.137 |  |
| 2026-12-06 21:08:43 | Ellagawa (Kalu Ganga) | 5.55 | 🟢 Normal | 0.142 | 🔺 Rising |
| 2026-12-06 21:07:04 | Badalgama (Maha Oya) | 3.04 | 🟢 Normal | 0.000 |  |
| 2026-12-06 21:06:12 | Putupaula (Kalu Ganga) | 0.76 | 🟢 Normal | -0.020 |  |
| 2026-12-06 21:06:11 | Holombuwa (Kelani Ganga) | 1.45 | 🟢 Normal | -0.225 |  |
| 2026-12-06 21:05:56 | Nagalagam Street (Kelani Ganga) | 0.55 | 🟢 Normal | 0.093 | 🔺 Rising |
| 2026-12-06 21:05:50 | Hanwella (Kelani Ganga) | 1.61 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-06 21:05:23 | Thawalama (Gin Ganga) | 2.58 | 🟢 Normal | 0.131 | 🔺 Rising |
| 2026-12-06 21:05:22 | Pitabeddara (Nilwala Ganga) | 3.58 | 🟢 Normal | 0.029 | 🔺 Rising |
| 2026-12-06 21:05:18 | Urawa (Nilwala Ganga) | 2.75 | 🟡 Alert | -0.150 |  |
| 2026-12-06 21:05:15 | Thanamalwila (Kirindi Oya) | 1.11 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-06 21:05:05 | Rathnapura (Kalu Ganga) | 2.50 | 🟢 Normal | 0.051 | 🔺 Rising |
| 2026-12-06 21:04:51 | Thalgahagoda (Nilwala Ganga) | 1.49 | 🟡 Alert | 0.032 | 🔺 Rising |
| 2026-12-06 21:04:45 | Peradeniya (Mahaweli Ganga) | 3.98 | 🟢 Normal | -0.217 |  |
| 2026-12-06 21:04:35 | Thaldena (Mahaweli Ganga) | 1.50 | 🟢 Normal | 0.049 | 🔺 Rising |
| 2026-12-06 21:04:34 | Baddegama (Gin Ganga) | 2.38 | 🟢 Normal | 0.097 | 🔺 Rising |
| 2026-12-06 21:04:13 | Dunamale (Aththanagalu Oya) | 2.00 | 🟢 Normal | 0.020 | 🔺 Rising |
| 2026-12-06 21:04:02 | Kalawellawa (Millakanda) (Kalu Ganga) | 3.31 | 🟢 Normal | -0.031 |  |
| 2026-12-06 21:03:51 | Moraketiya (Walawe Ganga) | 1.81 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-06 21:03:51 | Siyambalanduwa (Heda Oya) | 2.72 | 🟢 Normal | 0.426 | 🔺 Rising |
| 2026-12-06 21:03:38 | Horowpothana (Yan Oya) | 5.94 | 🟢 Normal | 0.055 | 🔺 Rising |
| 2026-12-06 21:03:12 | Kithulgala (Kelani Ganga) | 1.88 | 🟢 Normal | -0.010 |  |
| 2026-12-06 21:02:57 | Manampitiya (Mahaweli Ganga) | 4.24 | 🟡 Alert | 0.000 |  |
| 2026-12-06 21:02:48 | Moragaswewa (Deduru Oya) | 4.19 | 🟢 Normal | 0.030 | 🔺 Rising |
| 2026-12-06 21:02:36 | Magura (Kalu Ganga) | 2.12 | 🟢 Normal | 0.041 | 🔺 Rising |
| 2026-12-06 21:02:26 | Glencourse (Kelani Ganga) | 10.47 | 🟢 Normal | 0.383 | 🔺 Rising |
| 2026-12-06 21:02:24 | Kuda Oya (Kirindi Oya) | 1.58 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-06 21:02:10 | Nawalapitiya (Mahaweli Ganga) | 1.65 | 🟢 Normal | -0.051 |  |
| 2026-12-06 21:02:09 | Giriulla (Maha Oya) | 1.94 | 🟢 Normal | 0.050 | 🔺 Rising |
| 2026-12-06 21:02:04 | Nakkala (Kumbukkan Oya) | 1.67 | 🟢 Normal | 0.127 | 🔺 Rising |
| 2026-12-06 21:01:28 | Yaka Wewa (Ma Oya) | 0.78 | 🟢 Normal | 0.000 |  |
| 2026-12-06 21:01:23 | Manampitiya (Mahaweli Ganga) | 4.24 | 🟡 Alert | 0.000 |  |
| 2026-12-06 21:01:18 | Panadugama (Nilwala Ganga) | 5.90 | 🟡 Alert | 0.122 | 🔺 Rising |

## Latest by Station

*⌛ = Latest measurement is older than **24 hours**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-06 21:01:18 | Panadugama (Nilwala Ganga) | 5.90 | 🟡 Alert | 0.122 | 🔺 Rising |
| 2026-12-06 21:04:51 | Thalgahagoda (Nilwala Ganga) | 1.49 | 🟡 Alert | 0.032 | 🔺 Rising |
| 2026-12-06 21:02:57 | Manampitiya (Mahaweli Ganga) | 4.24 | 🟡 Alert | 0.000 |  |
| 2026-12-06 21:05:18 | Urawa (Nilwala Ganga) | 2.75 | 🟡 Alert | -0.150 |  |
| 2026-12-06 18:02:00 | Weraganthota (Mahaweli Ganga) | 1.65 | 🟢 Normal | 0.921 | 🔺 Rising |
| 2026-12-06 21:03:51 | Siyambalanduwa (Heda Oya) | 2.72 | 🟢 Normal | 0.426 | 🔺 Rising |
| 2026-12-06 21:02:26 | Glencourse (Kelani Ganga) | 10.47 | 🟢 Normal | 0.383 | 🔺 Rising |
| 2026-12-06 21:08:43 | Ellagawa (Kalu Ganga) | 5.55 | 🟢 Normal | 0.142 | 🔺 Rising |
| 2026-12-06 21:05:23 | Thawalama (Gin Ganga) | 2.58 | 🟢 Normal | 0.131 | 🔺 Rising |
| 2026-12-06 21:02:04 | Nakkala (Kumbukkan Oya) | 1.67 | 🟢 Normal | 0.127 | 🔺 Rising |
| 2026-12-06 21:04:34 | Baddegama (Gin Ganga) | 2.38 | 🟢 Normal | 0.097 | 🔺 Rising |
| 2026-12-06 21:05:56 | Nagalagam Street (Kelani Ganga) | 0.55 | 🟢 Normal | 0.093 | 🔺 Rising |
| 2026-12-06 21:03:38 | Horowpothana (Yan Oya) | 5.94 | 🟢 Normal | 0.055 | 🔺 Rising |
| 2026-12-06 21:05:05 | Rathnapura (Kalu Ganga) | 2.50 | 🟢 Normal | 0.051 | 🔺 Rising |
| 2026-12-06 21:02:09 | Giriulla (Maha Oya) | 1.94 | 🟢 Normal | 0.050 | 🔺 Rising |
| 2026-12-06 21:04:35 | Thaldena (Mahaweli Ganga) | 1.50 | 🟢 Normal | 0.049 | 🔺 Rising |
| 2026-12-06 21:02:36 | Magura (Kalu Ganga) | 2.12 | 🟢 Normal | 0.041 | 🔺 Rising |
| 2026-12-06 21:02:48 | Moragaswewa (Deduru Oya) | 4.19 | 🟢 Normal | 0.030 | 🔺 Rising |
| 2026-12-06 21:05:22 | Pitabeddara (Nilwala Ganga) | 3.58 | 🟢 Normal | 0.029 | 🔺 Rising |
| 2026-12-06 21:09:50 | Katharagama (Menik Ganga) | 0.02 | 🟢 Normal | 0.029 | 🔺 Rising |
| 2026-12-06 21:04:13 | Dunamale (Aththanagalu Oya) | 2.00 | 🟢 Normal | 0.020 | 🔺 Rising |
| 2026-12-06 21:03:51 | Moraketiya (Walawe Ganga) | 1.81 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-06 21:02:24 | Kuda Oya (Kirindi Oya) | 1.58 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-06 21:05:15 | Thanamalwila (Kirindi Oya) | 1.11 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-06 21:05:50 | Hanwella (Kelani Ganga) | 1.61 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-06 21:01:28 | Yaka Wewa (Ma Oya) | 0.78 | 🟢 Normal | 0.000 |  |
| 2026-12-06 21:07:04 | Badalgama (Maha Oya) | 3.04 | 🟢 Normal | 0.000 |  |
| 2026-12-06 18:14:00 | Thanthirimale (Malwathu Oya) | 2.08 | 🟢 Normal | 0.000 |  |
| 2026-12-06 20:04:13 | Wellawaya (Kirindi Oya) | 1.12 | 🟢 Normal | -0.010 |  |
| 2026-12-06 21:03:12 | Kithulgala (Kelani Ganga) | 1.88 | 🟢 Normal | -0.010 |  |
| 2026-12-06 21:11:57 | Norwood (Kelani Ganga) | 0.99 | 🟢 Normal | -0.018 |  |
| 2026-12-06 17:08:27 | Galgamuwa (Mee Oya) | 0.73 | 🟢 Normal | -0.018 |  |
| 2026-12-06 21:06:12 | Putupaula (Kalu Ganga) | 0.76 | 🟢 Normal | -0.020 |  |
| 2026-12-06 21:04:02 | Kalawellawa (Millakanda) (Kalu Ganga) | 3.31 | 🟢 Normal | -0.031 |  |
| 2026-12-06 21:02:10 | Nawalapitiya (Mahaweli Ganga) | 1.65 | 🟢 Normal | -0.051 |  |
| 2026-12-06 21:08:58 | Padiyathalawa (Maduru Oya) | 2.85 | 🟢 Normal | -0.137 |  |
| 2026-12-06 21:09:26 | Deraniyagala (Kelani Ganga) | 1.25 | 🟢 Normal | -0.153 |  |
| 2026-12-06 21:04:45 | Peradeniya (Mahaweli Ganga) | 3.98 | 🟢 Normal | -0.217 |  |
| 2026-12-06 21:06:11 | Holombuwa (Kelani Ganga) | 1.45 | 🟢 Normal | -0.225 |  |

## River Water Level Charts by Station

### Panadugama (Nilwala Ganga)

![Panadugama](images/stations/panadugama.png)

### Thalgahagoda (Nilwala Ganga)

![Thalgahagoda](images/stations/thalgahagoda.png)

### Manampitiya (Mahaweli Ganga)

![Manampitiya](images/stations/manampitiya.png)

### Urawa (Nilwala Ganga)

![Urawa](images/stations/urawa.png)

### Weraganthota (Mahaweli Ganga)

![Weraganthota](images/stations/weraganthota.png)

### Siyambalanduwa (Heda Oya)

![Siyambalanduwa](images/stations/siyambalanduwa.png)

### Glencourse (Kelani Ganga)

![Glencourse](images/stations/glencourse.png)

### Ellagawa (Kalu Ganga)

![Ellagawa](images/stations/ellagawa.png)

### Thawalama (Gin Ganga)

![Thawalama](images/stations/thawalama.png)

### Nakkala (Kumbukkan Oya)

![Nakkala](images/stations/nakkala.png)

### Baddegama (Gin Ganga)

![Baddegama](images/stations/baddegama.png)

### Nagalagam Street (Kelani Ganga)

![Nagalagam Street](images/stations/nagalagam-street.png)

### Horowpothana (Yan Oya)

![Horowpothana](images/stations/horowpothana.png)

### Rathnapura (Kalu Ganga)

![Rathnapura](images/stations/rathnapura.png)

### Giriulla (Maha Oya)

![Giriulla](images/stations/giriulla.png)

### Thaldena (Mahaweli Ganga)

![Thaldena](images/stations/thaldena.png)

### Magura (Kalu Ganga)

![Magura](images/stations/magura.png)

### Moragaswewa (Deduru Oya)

![Moragaswewa](images/stations/moragaswewa.png)

### Pitabeddara (Nilwala Ganga)

![Pitabeddara](images/stations/pitabeddara.png)

### Katharagama (Menik Ganga)

![Katharagama](images/stations/katharagama.png)

### Dunamale (Aththanagalu Oya)

![Dunamale](images/stations/dunamale.png)

### Moraketiya (Walawe Ganga)

![Moraketiya](images/stations/moraketiya.png)

### Kuda Oya (Kirindi Oya)

![Kuda Oya](images/stations/kuda-oya.png)

### Thanamalwila (Kirindi Oya)

![Thanamalwila](images/stations/thanamalwila.png)

### Hanwella (Kelani Ganga)

![Hanwella](images/stations/hanwella.png)

### Yaka Wewa (Ma Oya)

![Yaka Wewa](images/stations/yaka-wewa.png)

### Badalgama (Maha Oya)

![Badalgama](images/stations/badalgama.png)

### Thanthirimale (Malwathu Oya)

![Thanthirimale](images/stations/thanthirimale.png)

### Wellawaya (Kirindi Oya)

![Wellawaya](images/stations/wellawaya.png)

### Kithulgala (Kelani Ganga)

![Kithulgala](images/stations/kithulgala.png)

### Norwood (Kelani Ganga)

![Norwood](images/stations/norwood.png)

### Galgamuwa (Mee Oya)

![Galgamuwa](images/stations/galgamuwa.png)

### Putupaula (Kalu Ganga)

![Putupaula](images/stations/putupaula.png)

### Kalawellawa (Millakanda) (Kalu Ganga)

![Kalawellawa (Millakanda)](images/stations/kalawellawa-(millakanda).png)

### Nawalapitiya (Mahaweli Ganga)

![Nawalapitiya](images/stations/nawalapitiya.png)

### Padiyathalawa (Maduru Oya)

![Padiyathalawa](images/stations/padiyathalawa.png)

### Deraniyagala (Kelani Ganga)

![Deraniyagala](images/stations/deraniyagala.png)

### Peradeniya (Mahaweli Ganga)

![Peradeniya](images/stations/peradeniya.png)

### Holombuwa (Kelani Ganga)

![Holombuwa](images/stations/holombuwa.png)

![Maintainer](https://img.shields.io/badge/maintainer-nuuuwan-red)
![MadeWith](https://img.shields.io/badge/made_with-python-blue)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)