# lk_irrigation 🇱🇰

![Status: Live](https://img.shields.io/badge/status-live-brightgreen)
![LastUpdated](https://img.shields.io/badge/last_updated-2026--12--15_09:23:02-green)

Realtime Data about *River Water Levels* in Sri Lanka, from the [Irrigation Deptartment](https://www.irrigation.gov.lk)'s [Hydrology and Disaster Management](https://www.irrigation.gov.lk/web/index.php?option=com_content&view=article&id=27&Itemid=128&lang=en) Division.

- [Complete Dataset](data/rwlds) with **343,066 measurements** from **39** stations.
- [Scrape and load logic](src/lk_irrigation/rwld/RiverWaterLevelDataLoadMixin.py)
- [Original Data source](https://www.arcgis.com/apps/dashboards/2cffe83c9ff5497d97375498bdf3ff38)

🇱🇰 River water alerts: 🟡 Manampitiya — Alert; 🟡 Panadugama — Alert; 🟡 Moraketiya — Alert
Source: Sri Lanka Irrigation Department https://www.irrigation.gov.lk
Repo: https://github.com/nuuuwan/lk_irrigation
## River Water Level Map

![River Water Level Map](images/map.png)

## Latest measurements

*There were **40** measurements in the last **1 hour**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-15 09:23:02 | Pitabeddara (Nilwala Ganga) | 3.05 | 🟢 Normal | -12.704 |  |
| 2026-12-15 09:07:41 | Pitabeddara (Nilwala Ganga) | 6.30 | 🟠 Minor Flood | -12.704 |  |
| 2026-12-15 09:07:19 | Badalgama (Maha Oya) | 4.49 | 🟢 Normal | 0.065 | 🔺 Rising |
| 2026-12-15 09:06:18 | Padiyathalawa (Maduru Oya) | 1.15 | 🟢 Normal | -0.011 |  |
| 2026-12-15 09:06:07 | Magura (Kalu Ganga) | 1.75 | 🟢 Normal | -0.037 |  |
| 2026-12-15 09:05:34 | Panadugama (Nilwala Ganga) | 5.52 | 🟡 Alert | 0.020 | 🔺 Rising |
| 2026-12-15 09:05:29 | Holombuwa (Kelani Ganga) | 1.12 | 🟢 Normal | -0.030 |  |
| 2026-12-15 09:04:40 | Putupaula (Kalu Ganga) | 0.89 | 🟢 Normal | -0.020 |  |
| 2026-12-15 09:04:29 | Rathnapura (Kalu Ganga) | 4.20 | 🟢 Normal | -0.097 |  |
| 2026-12-15 09:04:24 | Galgamuwa (Mee Oya) | 1.07 | 🟢 Normal | 0.000 |  |
| 2026-12-15 09:04:20 | Urawa (Nilwala Ganga) | 1.55 | 🟢 Normal | -0.117 |  |
| 2026-12-15 09:04:14 | Kithulgala (Kelani Ganga) | 1.79 | 🟢 Normal | 0.000 |  |
| 2026-12-15 09:04:08 | Peradeniya (Mahaweli Ganga) | 3.53 | 🟢 Normal | 0.030 | 🔺 Rising |
| 2026-12-15 09:03:56 | Moragaswewa (Deduru Oya) | 3.97 | 🟢 Normal | 0.022 | 🔺 Rising |
| 2026-12-15 09:03:50 | Baddegama (Gin Ganga) | 2.24 | 🟢 Normal | -0.010 |  |
| 2026-12-15 09:03:38 | Manampitiya (Mahaweli Ganga) | 3.23 | 🟡 Alert | 0.030 | 🔺 Rising |
| 2026-12-15 09:03:28 | Hanwella (Kelani Ganga) | 4.03 | 🟢 Normal | 0.030 | 🔺 Rising |
| 2026-12-15 09:03:27 | Dunamale (Aththanagalu Oya) | 2.14 | 🟢 Normal | -0.041 |  |
| 2026-12-15 09:03:22 | Norwood (Kelani Ganga) | 0.92 | 🟢 Normal | -0.010 |  |
| 2026-12-15 09:03:21 | Katharagama (Menik Ganga) | 0.09 | 🟢 Normal | 0.000 |  |
| 2026-12-15 09:03:15 | Thawalama (Gin Ganga) | 2.10 | 🟢 Normal | 0.000 |  |
| 2026-12-15 09:03:07 | Thalgahagoda (Nilwala Ganga) | 0.97 | 🟢 Normal | 0.118 | 🔺 Rising |
| 2026-12-15 09:03:03 | Nakkala (Kumbukkan Oya) | 1.54 | 🟢 Normal | -0.019 |  |
| 2026-12-15 09:02:52 | Kalawellawa (Millakanda) (Kalu Ganga) | 3.14 | 🟢 Normal | 0.012 | 🔺 Rising |
| 2026-12-15 09:02:49 | Weraganthota (Mahaweli Ganga) | -0.51 | 🟢 Normal | 0.029 | 🔺 Rising |
| 2026-12-15 09:02:48 | Katharagama (Menik Ganga) | 0.09 | 🟢 Normal | 0.000 |  |
| 2026-12-15 09:02:46 | Moraketiya (Walawe Ganga) | 3.10 | 🟡 Alert | -0.020 |  |
| 2026-12-15 09:02:45 | Thanamalwila (Kirindi Oya) | 1.83 | 🟢 Normal | -0.059 |  |
| 2026-12-15 09:02:40 | Thanthirimale (Malwathu Oya) | 2.45 | 🟢 Normal | 0.000 |  |
| 2026-12-15 09:02:33 | Glencourse (Kelani Ganga) | 12.15 | 🟢 Normal | -0.238 |  |
| 2026-12-15 09:02:06 | Ellagawa (Kalu Ganga) | 6.79 | 🟢 Normal | 0.140 | 🔺 Rising |
| 2026-12-15 09:02:05 | Siyambalanduwa (Heda Oya) | 1.07 | 🟢 Normal | -0.011 |  |
| 2026-12-15 09:01:57 | Thaldena (Mahaweli Ganga) | 0.94 | 🟢 Normal | 0.000 |  |
| 2026-12-15 09:01:39 | Yaka Wewa (Ma Oya) | 0.58 | 🟢 Normal | 0.000 |  |
| 2026-12-15 09:01:36 | Giriulla (Maha Oya) | 3.24 | 🟢 Normal | -0.248 |  |
| 2026-12-15 09:01:31 | Nawalapitiya (Mahaweli Ganga) | 1.27 | 🟢 Normal | -0.020 |  |
| 2026-12-15 09:00:53 | Nagalagam Street (Kelani Ganga) | 0.52 | 🟢 Normal | -0.049 |  |
| 2026-12-15 09:00:39 | Horowpothana (Yan Oya) | 2.48 | 🟢 Normal | 0.000 |  |
| 2026-12-15 09:00:32 | Wellawaya (Kirindi Oya) | 1.30 | 🟢 Normal | 0.000 |  |
| 2026-12-15 09:00:28 | Kuda Oya (Kirindi Oya) | 1.71 | 🟢 Normal | -0.055 |  |

## Latest by Station

*⌛ = Latest measurement is older than **24 hours**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-15 09:03:38 | Manampitiya (Mahaweli Ganga) | 3.23 | 🟡 Alert | 0.030 | 🔺 Rising |
| 2026-12-15 09:05:34 | Panadugama (Nilwala Ganga) | 5.52 | 🟡 Alert | 0.020 | 🔺 Rising |
| 2026-12-15 09:02:46 | Moraketiya (Walawe Ganga) | 3.10 | 🟡 Alert | -0.020 |  |
| 2026-12-15 09:02:06 | Ellagawa (Kalu Ganga) | 6.79 | 🟢 Normal | 0.140 | 🔺 Rising |
| 2026-12-15 09:03:07 | Thalgahagoda (Nilwala Ganga) | 0.97 | 🟢 Normal | 0.118 | 🔺 Rising |
| 2026-12-15 09:07:19 | Badalgama (Maha Oya) | 4.49 | 🟢 Normal | 0.065 | 🔺 Rising |
| 2026-12-15 09:03:28 | Hanwella (Kelani Ganga) | 4.03 | 🟢 Normal | 0.030 | 🔺 Rising |
| 2026-12-15 09:04:08 | Peradeniya (Mahaweli Ganga) | 3.53 | 🟢 Normal | 0.030 | 🔺 Rising |
| 2026-12-15 09:02:49 | Weraganthota (Mahaweli Ganga) | -0.51 | 🟢 Normal | 0.029 | 🔺 Rising |
| 2026-12-15 09:03:56 | Moragaswewa (Deduru Oya) | 3.97 | 🟢 Normal | 0.022 | 🔺 Rising |
| 2026-12-15 09:02:52 | Kalawellawa (Millakanda) (Kalu Ganga) | 3.14 | 🟢 Normal | 0.012 | 🔺 Rising |
| 2026-12-15 09:04:14 | Kithulgala (Kelani Ganga) | 1.79 | 🟢 Normal | 0.000 |  |
| 2026-12-15 09:00:32 | Wellawaya (Kirindi Oya) | 1.30 | 🟢 Normal | 0.000 |  |
| 2026-12-15 09:01:39 | Yaka Wewa (Ma Oya) | 0.58 | 🟢 Normal | 0.000 |  |
| 2026-12-15 09:00:39 | Horowpothana (Yan Oya) | 2.48 | 🟢 Normal | 0.000 |  |
| 2026-12-15 09:04:24 | Galgamuwa (Mee Oya) | 1.07 | 🟢 Normal | 0.000 |  |
| 2026-12-15 09:01:57 | Thaldena (Mahaweli Ganga) | 0.94 | 🟢 Normal | 0.000 |  |
| 2026-12-15 09:03:21 | Katharagama (Menik Ganga) | 0.09 | 🟢 Normal | 0.000 |  |
| 2026-12-15 09:02:40 | Thanthirimale (Malwathu Oya) | 2.45 | 🟢 Normal | 0.000 |  |
| 2026-12-15 09:03:15 | Thawalama (Gin Ganga) | 2.10 | 🟢 Normal | 0.000 |  |
| 2026-12-15 09:03:50 | Baddegama (Gin Ganga) | 2.24 | 🟢 Normal | -0.010 |  |
| 2026-12-15 09:03:22 | Norwood (Kelani Ganga) | 0.92 | 🟢 Normal | -0.010 |  |
| 2026-12-15 09:02:05 | Siyambalanduwa (Heda Oya) | 1.07 | 🟢 Normal | -0.011 |  |
| 2026-12-15 09:06:18 | Padiyathalawa (Maduru Oya) | 1.15 | 🟢 Normal | -0.011 |  |
| 2026-12-15 09:03:03 | Nakkala (Kumbukkan Oya) | 1.54 | 🟢 Normal | -0.019 |  |
| 2026-12-15 09:01:31 | Nawalapitiya (Mahaweli Ganga) | 1.27 | 🟢 Normal | -0.020 |  |
| 2026-12-15 09:04:40 | Putupaula (Kalu Ganga) | 0.89 | 🟢 Normal | -0.020 |  |
| 2026-12-15 09:05:29 | Holombuwa (Kelani Ganga) | 1.12 | 🟢 Normal | -0.030 |  |
| 2026-12-15 09:06:07 | Magura (Kalu Ganga) | 1.75 | 🟢 Normal | -0.037 |  |
| 2026-12-15 09:03:27 | Dunamale (Aththanagalu Oya) | 2.14 | 🟢 Normal | -0.041 |  |
| 2026-12-15 09:00:53 | Nagalagam Street (Kelani Ganga) | 0.52 | 🟢 Normal | -0.049 |  |
| 2026-12-15 09:00:28 | Kuda Oya (Kirindi Oya) | 1.71 | 🟢 Normal | -0.055 |  |
| 2026-12-15 09:02:45 | Thanamalwila (Kirindi Oya) | 1.83 | 🟢 Normal | -0.059 |  |
| 2026-12-15 09:04:29 | Rathnapura (Kalu Ganga) | 4.20 | 🟢 Normal | -0.097 |  |
| 2026-12-15 09:04:20 | Urawa (Nilwala Ganga) | 1.55 | 🟢 Normal | -0.117 |  |
| 2026-12-15 08:03:21 | Deraniyagala (Kelani Ganga) | 1.05 | 🟢 Normal | -0.177 |  |
| 2026-12-15 09:02:33 | Glencourse (Kelani Ganga) | 12.15 | 🟢 Normal | -0.238 |  |
| 2026-12-15 09:01:36 | Giriulla (Maha Oya) | 3.24 | 🟢 Normal | -0.248 |  |
| 2026-12-15 09:23:02 | Pitabeddara (Nilwala Ganga) | 3.05 | 🟢 Normal | -12.704 |  |

## River Water Level Charts by Station

### Manampitiya (Mahaweli Ganga)

![Manampitiya](images/stations/manampitiya.png)

### Panadugama (Nilwala Ganga)

![Panadugama](images/stations/panadugama.png)

### Moraketiya (Walawe Ganga)

![Moraketiya](images/stations/moraketiya.png)

### Ellagawa (Kalu Ganga)

![Ellagawa](images/stations/ellagawa.png)

### Thalgahagoda (Nilwala Ganga)

![Thalgahagoda](images/stations/thalgahagoda.png)

### Badalgama (Maha Oya)

![Badalgama](images/stations/badalgama.png)

### Hanwella (Kelani Ganga)

![Hanwella](images/stations/hanwella.png)

### Peradeniya (Mahaweli Ganga)

![Peradeniya](images/stations/peradeniya.png)

### Weraganthota (Mahaweli Ganga)

![Weraganthota](images/stations/weraganthota.png)

### Moragaswewa (Deduru Oya)

![Moragaswewa](images/stations/moragaswewa.png)

### Kalawellawa (Millakanda) (Kalu Ganga)

![Kalawellawa (Millakanda)](images/stations/kalawellawa-(millakanda).png)

### Kithulgala (Kelani Ganga)

![Kithulgala](images/stations/kithulgala.png)

### Wellawaya (Kirindi Oya)

![Wellawaya](images/stations/wellawaya.png)

### Yaka Wewa (Ma Oya)

![Yaka Wewa](images/stations/yaka-wewa.png)

### Horowpothana (Yan Oya)

![Horowpothana](images/stations/horowpothana.png)

### Galgamuwa (Mee Oya)

![Galgamuwa](images/stations/galgamuwa.png)

### Thaldena (Mahaweli Ganga)

![Thaldena](images/stations/thaldena.png)

### Katharagama (Menik Ganga)

![Katharagama](images/stations/katharagama.png)

### Thanthirimale (Malwathu Oya)

![Thanthirimale](images/stations/thanthirimale.png)

### Thawalama (Gin Ganga)

![Thawalama](images/stations/thawalama.png)

### Baddegama (Gin Ganga)

![Baddegama](images/stations/baddegama.png)

### Norwood (Kelani Ganga)

![Norwood](images/stations/norwood.png)

### Siyambalanduwa (Heda Oya)

![Siyambalanduwa](images/stations/siyambalanduwa.png)

### Padiyathalawa (Maduru Oya)

![Padiyathalawa](images/stations/padiyathalawa.png)

### Nakkala (Kumbukkan Oya)

![Nakkala](images/stations/nakkala.png)

### Nawalapitiya (Mahaweli Ganga)

![Nawalapitiya](images/stations/nawalapitiya.png)

### Putupaula (Kalu Ganga)

![Putupaula](images/stations/putupaula.png)

### Holombuwa (Kelani Ganga)

![Holombuwa](images/stations/holombuwa.png)

### Magura (Kalu Ganga)

![Magura](images/stations/magura.png)

### Dunamale (Aththanagalu Oya)

![Dunamale](images/stations/dunamale.png)

### Nagalagam Street (Kelani Ganga)

![Nagalagam Street](images/stations/nagalagam-street.png)

### Kuda Oya (Kirindi Oya)

![Kuda Oya](images/stations/kuda-oya.png)

### Thanamalwila (Kirindi Oya)

![Thanamalwila](images/stations/thanamalwila.png)

### Rathnapura (Kalu Ganga)

![Rathnapura](images/stations/rathnapura.png)

### Urawa (Nilwala Ganga)

![Urawa](images/stations/urawa.png)

### Deraniyagala (Kelani Ganga)

![Deraniyagala](images/stations/deraniyagala.png)

### Glencourse (Kelani Ganga)

![Glencourse](images/stations/glencourse.png)

### Giriulla (Maha Oya)

![Giriulla](images/stations/giriulla.png)

### Pitabeddara (Nilwala Ganga)

![Pitabeddara](images/stations/pitabeddara.png)

![Maintainer](https://img.shields.io/badge/maintainer-nuuuwan-red)
![MadeWith](https://img.shields.io/badge/made_with-python-blue)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)