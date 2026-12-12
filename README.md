# lk_irrigation 🇱🇰

![Status: Live](https://img.shields.io/badge/status-live-brightgreen)
![LastUpdated](https://img.shields.io/badge/last_updated-2026--12--13_05:03:03-green)

Realtime Data about *River Water Levels* in Sri Lanka, from the [Irrigation Deptartment](https://www.irrigation.gov.lk)'s [Hydrology and Disaster Management](https://www.irrigation.gov.lk/web/index.php?option=com_content&view=article&id=27&Itemid=128&lang=en) Division.

- [Complete Dataset](data/rwlds) with **341,091 measurements** from **39** stations.
- [Scrape and load logic](src/lk_irrigation/rwld/RiverWaterLevelDataLoadMixin.py)
- [Original Data source](https://www.arcgis.com/apps/dashboards/2cffe83c9ff5497d97375498bdf3ff38)

🇱🇰 River water alerts: 🟡 Manampitiya — Alert; 🟡 Thanthirimale — Alert
Source: Sri Lanka Irrigation Department https://www.irrigation.gov.lk
Repo: https://github.com/nuuuwan/lk_irrigation
## River Water Level Map

![River Water Level Map](images/map.png)

## Latest measurements

*There were **28** measurements in the last **1 hour**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-13 05:03:03 | Manampitiya (Mahaweli Ganga) | 4.20 | 🟡 Alert | 0.207 | 🔺 Rising |
| 2026-12-13 05:02:39 | Ellagawa (Kalu Ganga) | 5.94 | 🟢 Normal | -0.040 |  |
| 2026-12-13 05:02:31 | Deraniyagala (Kelani Ganga) | 0.66 | 🟢 Normal | -0.062 |  |
| 2026-12-13 05:02:30 | Giriulla (Maha Oya) | 1.78 | 🟢 Normal | 0.020 | 🔺 Rising |
| 2026-12-13 05:02:15 | Katharagama (Menik Ganga) | 0.09 | 🟢 Normal | -0.069 |  |
| 2026-12-13 05:02:15 | Kithulgala (Kelani Ganga) | 1.66 | 🟢 Normal | 0.000 |  |
| 2026-12-13 05:02:11 | Siyambalanduwa (Heda Oya) | 1.65 | 🟢 Normal | -0.042 |  |
| 2026-12-13 05:02:07 | Thanamalwila (Kirindi Oya) | 1.10 | 🟢 Normal | -0.020 |  |
| 2026-12-13 05:01:58 | Moragaswewa (Deduru Oya) | 2.15 | 🟢 Normal | 0.474 | 🔺 Rising |
| 2026-12-13 05:01:55 | Yaka Wewa (Ma Oya) | 0.58 | 🟢 Normal | 0.000 |  |
| 2026-12-13 05:01:54 | Norwood (Kelani Ganga) | 1.00 | 🟢 Normal | -0.021 |  |
| 2026-12-13 05:01:51 | Glencourse (Kelani Ganga) | 10.65 | 🟢 Normal | -0.134 |  |
| 2026-12-13 05:01:43 | Padiyathalawa (Maduru Oya) | 1.65 | 🟢 Normal | 0.000 |  |
| 2026-12-13 05:01:41 | Peradeniya (Mahaweli Ganga) | 3.68 | 🟢 Normal | 0.000 |  |
| 2026-12-13 05:01:23 | Kuda Oya (Kirindi Oya) | 1.56 | 🟢 Normal | 0.000 |  |
| 2026-12-13 05:01:19 | Urawa (Nilwala Ganga) | 0.75 | 🟢 Normal | 0.000 |  |
| 2026-12-13 05:01:15 | Moraketiya (Walawe Ganga) | 1.70 | 🟢 Normal | -162.000 |  |
| 2026-12-13 05:01:13 | Moraketiya (Walawe Ganga) | 1.79 | 🟢 Normal | -162.000 |  |
| 2026-12-13 05:00:56 | Thalgahagoda (Nilwala Ganga) | 0.72 | 🟢 Normal | 0.047 | 🔺 Rising |
| 2026-12-13 05:00:46 | Pitabeddara (Nilwala Ganga) | 1.04 | 🟢 Normal | 0.000 |  |
| 2026-12-13 05:00:45 | Nakkala (Kumbukkan Oya) | 1.87 | 🟢 Normal | -0.130 |  |
| 2026-12-13 04:37:45 | Nakkala (Kumbukkan Oya) | 1.92 | 🟢 Normal | -0.130 |  |
| 2026-12-13 04:35:11 | Thalgahagoda (Nilwala Ganga) | 0.70 | 🟢 Normal | 0.047 | 🔺 Rising |
| 2026-12-13 04:20:21 | Dunamale (Aththanagalu Oya) | 1.32 | 🟢 Normal | 0.000 |  |
| 2026-12-13 04:16:55 | Glencourse (Kelani Ganga) | 10.75 | 🟢 Normal | -0.134 |  |
| 2026-12-13 04:15:21 | Moraketiya (Walawe Ganga) | 1.70 | 🟢 Normal | -162.000 |  |
| 2026-12-13 04:14:53 | Moraketiya (Walawe Ganga) | 1.70 | 🟢 Normal | -162.000 |  |
| 2026-12-13 04:13:15 | Thawalama (Gin Ganga) | 1.70 | 🟢 Normal | -0.008 |  |

## Latest by Station

*⌛ = Latest measurement is older than **24 hours**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-13 05:03:03 | Manampitiya (Mahaweli Ganga) | 4.20 | 🟡 Alert | 0.207 | 🔺 Rising |
| 2026-12-12 18:00:44 | Thanthirimale (Malwathu Oya) | 6.00 | 🟡 Alert | -0.071 |  |
| 2026-12-13 03:02:46 | Kalawellawa (Millakanda) (Kalu Ganga) | 2.46 | 🟢 Normal | 8.471 | 🔺 Rising |
| 2026-12-13 04:12:27 | Baddegama (Gin Ganga) | 1.38 | 🟢 Normal | 4.000 | 🔺 Rising |
| 2026-12-13 05:01:58 | Moragaswewa (Deduru Oya) | 2.15 | 🟢 Normal | 0.474 | 🔺 Rising |
| 2026-12-13 05:00:56 | Thalgahagoda (Nilwala Ganga) | 0.72 | 🟢 Normal | 0.047 | 🔺 Rising |
| 2026-12-13 04:04:39 | Hanwella (Kelani Ganga) | 2.72 | 🟢 Normal | 0.042 | 🔺 Rising |
| 2026-12-13 04:11:50 | Nagalagam Street (Kelani Ganga) | 0.79 | 🟢 Normal | 0.029 | 🔺 Rising |
| 2026-12-13 01:14:50 | Putupaula (Kalu Ganga) | 0.51 | 🟢 Normal | 0.026 | 🔺 Rising |
| 2026-12-13 05:02:30 | Giriulla (Maha Oya) | 1.78 | 🟢 Normal | 0.020 | 🔺 Rising |
| 2026-12-13 04:07:33 | Badalgama (Maha Oya) | 2.90 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-13 04:09:45 | Holombuwa (Kelani Ganga) | 0.77 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-13 05:02:15 | Kithulgala (Kelani Ganga) | 1.66 | 🟢 Normal | 0.000 |  |
| 2026-12-12 18:06:44 | Weraganthota (Mahaweli Ganga) | -0.02 | 🟢 Normal | 0.000 |  |
| 2026-12-13 05:01:55 | Yaka Wewa (Ma Oya) | 0.58 | 🟢 Normal | 0.000 |  |
| 2026-12-12 18:02:42 | Galgamuwa (Mee Oya) | 0.35 | 🟢 Normal | 0.000 |  |
| 2026-12-13 05:00:46 | Pitabeddara (Nilwala Ganga) | 1.04 | 🟢 Normal | 0.000 |  |
| 2026-12-13 03:27:05 | Panadugama (Nilwala Ganga) | 3.45 | 🟢 Normal | 0.000 |  |
| 2026-12-13 05:01:43 | Padiyathalawa (Maduru Oya) | 1.65 | 🟢 Normal | 0.000 |  |
| 2026-12-13 04:20:21 | Dunamale (Aththanagalu Oya) | 1.32 | 🟢 Normal | 0.000 |  |
| 2026-12-13 05:01:41 | Peradeniya (Mahaweli Ganga) | 3.68 | 🟢 Normal | 0.000 |  |
| 2026-12-13 05:01:19 | Urawa (Nilwala Ganga) | 0.75 | 🟢 Normal | 0.000 |  |
| 2026-12-13 05:01:23 | Kuda Oya (Kirindi Oya) | 1.56 | 🟢 Normal | 0.000 |  |
| 2026-12-13 04:13:15 | Thawalama (Gin Ganga) | 1.70 | 🟢 Normal | -0.008 |  |
| 2026-12-13 04:02:10 | Horowpothana (Yan Oya) | 2.33 | 🟢 Normal | -0.020 |  |
| 2026-12-13 05:02:07 | Thanamalwila (Kirindi Oya) | 1.10 | 🟢 Normal | -0.020 |  |
| 2026-12-13 05:01:54 | Norwood (Kelani Ganga) | 1.00 | 🟢 Normal | -0.021 |  |
| 2026-12-13 05:02:39 | Ellagawa (Kalu Ganga) | 5.94 | 🟢 Normal | -0.040 |  |
| 2026-12-13 05:02:11 | Siyambalanduwa (Heda Oya) | 1.65 | 🟢 Normal | -0.042 |  |
| 2026-12-13 04:03:40 | Nawalapitiya (Mahaweli Ganga) | 1.36 | 🟢 Normal | -0.053 |  |
| 2026-12-13 04:01:56 | Wellawaya (Kirindi Oya) | 1.15 | 🟢 Normal | -0.059 |  |
| 2026-12-13 05:02:31 | Deraniyagala (Kelani Ganga) | 0.66 | 🟢 Normal | -0.062 |  |
| 2026-12-13 05:02:15 | Katharagama (Menik Ganga) | 0.09 | 🟢 Normal | -0.069 |  |
| 2026-12-13 04:01:35 | Thaldena (Mahaweli Ganga) | 1.20 | 🟢 Normal | -0.080 |  |
| 2026-12-13 04:09:35 | Rathnapura (Kalu Ganga) | 2.23 | 🟢 Normal | -0.111 |  |
| 2026-12-13 05:00:45 | Nakkala (Kumbukkan Oya) | 1.87 | 🟢 Normal | -0.130 |  |
| 2026-12-13 05:01:51 | Glencourse (Kelani Ganga) | 10.65 | 🟢 Normal | -0.134 |  |
| 2026-12-13 05:01:15 | Moraketiya (Walawe Ganga) | 1.70 | 🟢 Normal | -162.000 |  |
| 2026-12-13 03:11:31 | Magura (Kalu Ganga) | 2.55 | 🟢 Normal | -684.000 |  |

## River Water Level Charts by Station

### Manampitiya (Mahaweli Ganga)

![Manampitiya](images/stations/manampitiya.png)

### Thanthirimale (Malwathu Oya)

![Thanthirimale](images/stations/thanthirimale.png)

### Kalawellawa (Millakanda) (Kalu Ganga)

![Kalawellawa (Millakanda)](images/stations/kalawellawa-(millakanda).png)

### Baddegama (Gin Ganga)

![Baddegama](images/stations/baddegama.png)

### Moragaswewa (Deduru Oya)

![Moragaswewa](images/stations/moragaswewa.png)

### Thalgahagoda (Nilwala Ganga)

![Thalgahagoda](images/stations/thalgahagoda.png)

### Hanwella (Kelani Ganga)

![Hanwella](images/stations/hanwella.png)

### Nagalagam Street (Kelani Ganga)

![Nagalagam Street](images/stations/nagalagam-street.png)

### Putupaula (Kalu Ganga)

![Putupaula](images/stations/putupaula.png)

### Giriulla (Maha Oya)

![Giriulla](images/stations/giriulla.png)

### Badalgama (Maha Oya)

![Badalgama](images/stations/badalgama.png)

### Holombuwa (Kelani Ganga)

![Holombuwa](images/stations/holombuwa.png)

### Kithulgala (Kelani Ganga)

![Kithulgala](images/stations/kithulgala.png)

### Weraganthota (Mahaweli Ganga)

![Weraganthota](images/stations/weraganthota.png)

### Yaka Wewa (Ma Oya)

![Yaka Wewa](images/stations/yaka-wewa.png)

### Galgamuwa (Mee Oya)

![Galgamuwa](images/stations/galgamuwa.png)

### Pitabeddara (Nilwala Ganga)

![Pitabeddara](images/stations/pitabeddara.png)

### Panadugama (Nilwala Ganga)

![Panadugama](images/stations/panadugama.png)

### Padiyathalawa (Maduru Oya)

![Padiyathalawa](images/stations/padiyathalawa.png)

### Dunamale (Aththanagalu Oya)

![Dunamale](images/stations/dunamale.png)

### Peradeniya (Mahaweli Ganga)

![Peradeniya](images/stations/peradeniya.png)

### Urawa (Nilwala Ganga)

![Urawa](images/stations/urawa.png)

### Kuda Oya (Kirindi Oya)

![Kuda Oya](images/stations/kuda-oya.png)

### Thawalama (Gin Ganga)

![Thawalama](images/stations/thawalama.png)

### Horowpothana (Yan Oya)

![Horowpothana](images/stations/horowpothana.png)

### Thanamalwila (Kirindi Oya)

![Thanamalwila](images/stations/thanamalwila.png)

### Norwood (Kelani Ganga)

![Norwood](images/stations/norwood.png)

### Ellagawa (Kalu Ganga)

![Ellagawa](images/stations/ellagawa.png)

### Siyambalanduwa (Heda Oya)

![Siyambalanduwa](images/stations/siyambalanduwa.png)

### Nawalapitiya (Mahaweli Ganga)

![Nawalapitiya](images/stations/nawalapitiya.png)

### Wellawaya (Kirindi Oya)

![Wellawaya](images/stations/wellawaya.png)

### Deraniyagala (Kelani Ganga)

![Deraniyagala](images/stations/deraniyagala.png)

### Katharagama (Menik Ganga)

![Katharagama](images/stations/katharagama.png)

### Thaldena (Mahaweli Ganga)

![Thaldena](images/stations/thaldena.png)

### Rathnapura (Kalu Ganga)

![Rathnapura](images/stations/rathnapura.png)

### Nakkala (Kumbukkan Oya)

![Nakkala](images/stations/nakkala.png)

### Glencourse (Kelani Ganga)

![Glencourse](images/stations/glencourse.png)

### Moraketiya (Walawe Ganga)

![Moraketiya](images/stations/moraketiya.png)

### Magura (Kalu Ganga)

![Magura](images/stations/magura.png)

![Maintainer](https://img.shields.io/badge/maintainer-nuuuwan-red)
![MadeWith](https://img.shields.io/badge/made_with-python-blue)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)