# lk_irrigation 🇱🇰

![Status: Live](https://img.shields.io/badge/status-live-brightgreen)
![LastUpdated](https://img.shields.io/badge/last_updated-2026--12--13_07:06:24-green)

Realtime Data about *River Water Levels* in Sri Lanka, from the [Irrigation Deptartment](https://www.irrigation.gov.lk)'s [Hydrology and Disaster Management](https://www.irrigation.gov.lk/web/index.php?option=com_content&view=article&id=27&Itemid=128&lang=en) Division.

- [Complete Dataset](data/rwlds) with **341,181 measurements** from **39** stations.
- [Scrape and load logic](src/lk_irrigation/rwld/RiverWaterLevelDataLoadMixin.py)
- [Original Data source](https://www.arcgis.com/apps/dashboards/2cffe83c9ff5497d97375498bdf3ff38)

🇱🇰 River water alerts: 🟠 Manampitiya — Minor Flood
Source: Sri Lanka Irrigation Department https://www.irrigation.gov.lk
Repo: https://github.com/nuuuwan/lk_irrigation
## River Water Level Map

![River Water Level Map](images/map.png)

## Latest measurements

*There were **30** measurements in the last **1 hour**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-13 07:06:24 | Dunamale (Aththanagalu Oya) | 1.32 | 🟢 Normal | 0.000 |  |
| 2026-12-13 07:06:19 | Badalgama (Maha Oya) | 2.94 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-13 07:06:04 | Manampitiya (Mahaweli Ganga) | 4.66 | 🟠 Minor Flood | 0.194 | 🔺 Rising |
| 2026-12-13 07:06:02 | Galgamuwa (Mee Oya) | 0.86 | 🟢 Normal | 0.040 | 🔺 Rising |
| 2026-12-13 07:05:43 | Siyambalanduwa (Heda Oya) | 1.48 | 🟢 Normal | -0.087 |  |
| 2026-12-13 07:05:17 | Deraniyagala (Kelani Ganga) | 0.69 | 🟢 Normal | 0.050 | 🔺 Rising |
| 2026-12-13 07:05:04 | Thaldena (Mahaweli Ganga) | 1.15 | 🟢 Normal | -0.030 |  |
| 2026-12-13 07:04:37 | Putupaula (Kalu Ganga) | 0.95 | 🟢 Normal | 0.234 | 🔺 Rising |
| 2026-12-13 07:04:01 | Rathnapura (Kalu Ganga) | 1.93 | 🟢 Normal | -0.090 |  |
| 2026-12-13 07:03:42 | Norwood (Kelani Ganga) | 0.96 | 🟢 Normal | -0.030 |  |
| 2026-12-13 07:03:41 | Moraketiya (Walawe Ganga) | 1.70 | 🟢 Normal | 0.000 |  |
| 2026-12-13 07:03:23 | Nagalagam Street (Kelani Ganga) | 0.59 | 🟢 Normal | -0.145 |  |
| 2026-12-13 07:03:09 | Hanwella (Kelani Ganga) | 2.65 | 🟢 Normal | -0.073 |  |
| 2026-12-13 07:02:42 | Peradeniya (Mahaweli Ganga) | 3.54 | 🟢 Normal | -0.090 |  |
| 2026-12-13 07:02:40 | Glencourse (Kelani Ganga) | 10.44 | 🟢 Normal | -0.091 |  |
| 2026-12-13 07:02:09 | Thanamalwila (Kirindi Oya) | 1.13 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-13 07:02:00 | Yaka Wewa (Ma Oya) | 0.58 | 🟢 Normal | 0.000 |  |
| 2026-12-13 07:01:55 | Ellagawa (Kalu Ganga) | 5.90 | 🟢 Normal | 0.000 |  |
| 2026-12-13 07:01:48 | Weraganthota (Mahaweli Ganga) | 0.61 | 🟢 Normal | -0.222 |  |
| 2026-12-13 07:01:36 | Kithulgala (Kelani Ganga) | 1.80 | 🟢 Normal | 0.142 | 🔺 Rising |
| 2026-12-13 07:01:26 | Nawalapitiya (Mahaweli Ganga) | 1.27 | 🟢 Normal | -0.021 |  |
| 2026-12-13 07:01:25 | Giriulla (Maha Oya) | 1.79 | 🟢 Normal | 0.000 |  |
| 2026-12-13 07:01:25 | Moragaswewa (Deduru Oya) | 2.97 | 🟢 Normal | 0.111 | 🔺 Rising |
| 2026-12-13 07:01:07 | Kuda Oya (Kirindi Oya) | 1.56 | 🟢 Normal | 0.000 |  |
| 2026-12-13 07:00:48 | Thanthirimale (Malwathu Oya) | 3.13 | 🟢 Normal | -0.221 |  |
| 2026-12-13 07:00:35 | Pitabeddara (Nilwala Ganga) | 1.03 | 🟢 Normal | -0.011 |  |
| 2026-12-13 07:00:25 | Nakkala (Kumbukkan Oya) | 1.82 | 🟢 Normal | -0.033 |  |
| 2026-12-13 07:00:21 | Wellawaya (Kirindi Oya) | 1.09 | 🟢 Normal | 0.000 |  |
| 2026-12-13 06:36:11 | Galgamuwa (Mee Oya) | 0.84 | 🟢 Normal | 0.040 | 🔺 Rising |
| 2026-12-13 06:21:22 | Thalgahagoda (Nilwala Ganga) | 0.82 | 🟢 Normal | 0.000 |  |

## Latest by Station

*⌛ = Latest measurement is older than **24 hours**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-13 07:06:04 | Manampitiya (Mahaweli Ganga) | 4.66 | 🟠 Minor Flood | 0.194 | 🔺 Rising |
| 2026-12-13 07:04:37 | Putupaula (Kalu Ganga) | 0.95 | 🟢 Normal | 0.234 | 🔺 Rising |
| 2026-12-13 07:01:36 | Kithulgala (Kelani Ganga) | 1.80 | 🟢 Normal | 0.142 | 🔺 Rising |
| 2026-12-13 07:01:25 | Moragaswewa (Deduru Oya) | 2.97 | 🟢 Normal | 0.111 | 🔺 Rising |
| 2026-12-13 06:01:17 | Kalawellawa (Millakanda) (Kalu Ganga) | 2.73 | 🟢 Normal | 0.107 | 🔺 Rising |
| 2026-12-13 07:05:17 | Deraniyagala (Kelani Ganga) | 0.69 | 🟢 Normal | 0.050 | 🔺 Rising |
| 2026-12-13 06:09:16 | Padiyathalawa (Maduru Oya) | 1.70 | 🟢 Normal | 0.044 | 🔺 Rising |
| 2026-12-13 07:06:02 | Galgamuwa (Mee Oya) | 0.86 | 🟢 Normal | 0.040 | 🔺 Rising |
| 2026-12-13 06:03:38 | Baddegama (Gin Ganga) | 1.44 | 🟢 Normal | 0.031 | 🔺 Rising |
| 2026-12-13 06:10:02 | Panadugama (Nilwala Ganga) | 3.46 | 🟢 Normal | 0.019 | 🔺 Rising |
| 2026-12-13 07:06:19 | Badalgama (Maha Oya) | 2.94 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-13 07:02:09 | Thanamalwila (Kirindi Oya) | 1.13 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-13 07:00:21 | Wellawaya (Kirindi Oya) | 1.09 | 🟢 Normal | 0.000 |  |
| 2026-12-13 07:02:00 | Yaka Wewa (Ma Oya) | 0.58 | 🟢 Normal | 0.000 |  |
| 2026-12-13 07:01:25 | Giriulla (Maha Oya) | 1.79 | 🟢 Normal | 0.000 |  |
| 2026-12-13 06:08:03 | Horowpothana (Yan Oya) | 2.29 | 🟢 Normal | 0.000 |  |
| 2026-12-13 07:01:55 | Ellagawa (Kalu Ganga) | 5.90 | 🟢 Normal | 0.000 |  |
| 2026-12-13 07:03:41 | Moraketiya (Walawe Ganga) | 1.70 | 🟢 Normal | 0.000 |  |
| 2026-12-13 07:06:24 | Dunamale (Aththanagalu Oya) | 1.32 | 🟢 Normal | 0.000 |  |
| 2026-12-13 06:05:04 | Urawa (Nilwala Ganga) | 0.75 | 🟢 Normal | 0.000 |  |
| 2026-12-13 06:21:22 | Thalgahagoda (Nilwala Ganga) | 0.82 | 🟢 Normal | 0.000 |  |
| 2026-12-13 07:01:07 | Kuda Oya (Kirindi Oya) | 1.56 | 🟢 Normal | 0.000 |  |
| 2026-12-13 06:09:29 | Holombuwa (Kelani Ganga) | 0.76 | 🟢 Normal | -0.010 |  |
| 2026-12-13 07:00:35 | Pitabeddara (Nilwala Ganga) | 1.03 | 🟢 Normal | -0.011 |  |
| 2026-12-13 07:01:26 | Nawalapitiya (Mahaweli Ganga) | 1.27 | 🟢 Normal | -0.021 |  |
| 2026-12-13 06:08:37 | Katharagama (Menik Ganga) | 0.06 | 🟢 Normal | -0.027 |  |
| 2026-12-13 06:09:50 | Thawalama (Gin Ganga) | 1.65 | 🟢 Normal | -0.028 |  |
| 2026-12-13 07:05:04 | Thaldena (Mahaweli Ganga) | 1.15 | 🟢 Normal | -0.030 |  |
| 2026-12-13 07:03:42 | Norwood (Kelani Ganga) | 0.96 | 🟢 Normal | -0.030 |  |
| 2026-12-13 07:00:25 | Nakkala (Kumbukkan Oya) | 1.82 | 🟢 Normal | -0.033 |  |
| 2026-12-13 07:03:09 | Hanwella (Kelani Ganga) | 2.65 | 🟢 Normal | -0.073 |  |
| 2026-12-13 07:05:43 | Siyambalanduwa (Heda Oya) | 1.48 | 🟢 Normal | -0.087 |  |
| 2026-12-13 07:02:42 | Peradeniya (Mahaweli Ganga) | 3.54 | 🟢 Normal | -0.090 |  |
| 2026-12-13 07:04:01 | Rathnapura (Kalu Ganga) | 1.93 | 🟢 Normal | -0.090 |  |
| 2026-12-13 07:02:40 | Glencourse (Kelani Ganga) | 10.44 | 🟢 Normal | -0.091 |  |
| 2026-12-13 07:03:23 | Nagalagam Street (Kelani Ganga) | 0.59 | 🟢 Normal | -0.145 |  |
| 2026-12-13 07:00:48 | Thanthirimale (Malwathu Oya) | 3.13 | 🟢 Normal | -0.221 |  |
| 2026-12-13 07:01:48 | Weraganthota (Mahaweli Ganga) | 0.61 | 🟢 Normal | -0.222 |  |
| 2026-12-13 06:00:37 | Magura (Kalu Ganga) | 2.15 | 🟢 Normal | -0.606 |  |

## River Water Level Charts by Station

### Manampitiya (Mahaweli Ganga)

![Manampitiya](images/stations/manampitiya.png)

### Putupaula (Kalu Ganga)

![Putupaula](images/stations/putupaula.png)

### Kithulgala (Kelani Ganga)

![Kithulgala](images/stations/kithulgala.png)

### Moragaswewa (Deduru Oya)

![Moragaswewa](images/stations/moragaswewa.png)

### Kalawellawa (Millakanda) (Kalu Ganga)

![Kalawellawa (Millakanda)](images/stations/kalawellawa-(millakanda).png)

### Deraniyagala (Kelani Ganga)

![Deraniyagala](images/stations/deraniyagala.png)

### Padiyathalawa (Maduru Oya)

![Padiyathalawa](images/stations/padiyathalawa.png)

### Galgamuwa (Mee Oya)

![Galgamuwa](images/stations/galgamuwa.png)

### Baddegama (Gin Ganga)

![Baddegama](images/stations/baddegama.png)

### Panadugama (Nilwala Ganga)

![Panadugama](images/stations/panadugama.png)

### Badalgama (Maha Oya)

![Badalgama](images/stations/badalgama.png)

### Thanamalwila (Kirindi Oya)

![Thanamalwila](images/stations/thanamalwila.png)

### Wellawaya (Kirindi Oya)

![Wellawaya](images/stations/wellawaya.png)

### Yaka Wewa (Ma Oya)

![Yaka Wewa](images/stations/yaka-wewa.png)

### Giriulla (Maha Oya)

![Giriulla](images/stations/giriulla.png)

### Horowpothana (Yan Oya)

![Horowpothana](images/stations/horowpothana.png)

### Ellagawa (Kalu Ganga)

![Ellagawa](images/stations/ellagawa.png)

### Moraketiya (Walawe Ganga)

![Moraketiya](images/stations/moraketiya.png)

### Dunamale (Aththanagalu Oya)

![Dunamale](images/stations/dunamale.png)

### Urawa (Nilwala Ganga)

![Urawa](images/stations/urawa.png)

### Thalgahagoda (Nilwala Ganga)

![Thalgahagoda](images/stations/thalgahagoda.png)

### Kuda Oya (Kirindi Oya)

![Kuda Oya](images/stations/kuda-oya.png)

### Holombuwa (Kelani Ganga)

![Holombuwa](images/stations/holombuwa.png)

### Pitabeddara (Nilwala Ganga)

![Pitabeddara](images/stations/pitabeddara.png)

### Nawalapitiya (Mahaweli Ganga)

![Nawalapitiya](images/stations/nawalapitiya.png)

### Katharagama (Menik Ganga)

![Katharagama](images/stations/katharagama.png)

### Thawalama (Gin Ganga)

![Thawalama](images/stations/thawalama.png)

### Thaldena (Mahaweli Ganga)

![Thaldena](images/stations/thaldena.png)

### Norwood (Kelani Ganga)

![Norwood](images/stations/norwood.png)

### Nakkala (Kumbukkan Oya)

![Nakkala](images/stations/nakkala.png)

### Hanwella (Kelani Ganga)

![Hanwella](images/stations/hanwella.png)

### Siyambalanduwa (Heda Oya)

![Siyambalanduwa](images/stations/siyambalanduwa.png)

### Peradeniya (Mahaweli Ganga)

![Peradeniya](images/stations/peradeniya.png)

### Rathnapura (Kalu Ganga)

![Rathnapura](images/stations/rathnapura.png)

### Glencourse (Kelani Ganga)

![Glencourse](images/stations/glencourse.png)

### Nagalagam Street (Kelani Ganga)

![Nagalagam Street](images/stations/nagalagam-street.png)

### Thanthirimale (Malwathu Oya)

![Thanthirimale](images/stations/thanthirimale.png)

### Weraganthota (Mahaweli Ganga)

![Weraganthota](images/stations/weraganthota.png)

### Magura (Kalu Ganga)

![Magura](images/stations/magura.png)

![Maintainer](https://img.shields.io/badge/maintainer-nuuuwan-red)
![MadeWith](https://img.shields.io/badge/made_with-python-blue)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)