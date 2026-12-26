# lk_irrigation 🇱🇰

![Status: Live](https://img.shields.io/badge/status-live-brightgreen)
![LastUpdated](https://img.shields.io/badge/last_updated-2026--12--26_09:28:09-green)

Realtime Data about *River Water Levels* in Sri Lanka, from the [Irrigation Deptartment](https://www.irrigation.gov.lk)'s [Hydrology and Disaster Management](https://www.irrigation.gov.lk/web/index.php?option=com_content&view=article&id=27&Itemid=128&lang=en) Division.

- [Complete Dataset](data/rwlds) with **352,921 measurements** from **39** stations.
- [Scrape and load logic](src/lk_irrigation/rwld/RiverWaterLevelDataLoadMixin.py)
- [Original Data source](https://www.arcgis.com/apps/dashboards/2cffe83c9ff5497d97375498bdf3ff38)

🇱🇰 River water alerts: 🟡 Manampitiya — Alert
Source: Sri Lanka Irrigation Department https://www.irrigation.gov.lk
Repo: https://github.com/nuuuwan/lk_irrigation
## River Water Level Map

![River Water Level Map](images/map.png)

## Latest measurements

*There were **42** measurements in the last **1 hour**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-26 09:28:09 | Panadugama (Nilwala Ganga) | 4.27 | 🟢 Normal | 0.109 | 🔺 Rising |
| 2026-12-26 09:18:49 | Galgamuwa (Mee Oya) | 0.26 | 🟢 Normal | 0.000 |  |
| 2026-12-26 09:18:00 | Thalgahagoda (Nilwala Ganga) | 1.06 | 🟢 Normal | -0.089 |  |
| 2026-12-26 09:11:37 | Panadugama (Nilwala Ganga) | 4.24 | 🟢 Normal | 0.109 | 🔺 Rising |
| 2026-12-26 09:09:44 | Rathnapura (Kalu Ganga) | 1.71 | 🟢 Normal | -0.055 |  |
| 2026-12-26 09:09:40 | Thanthirimale (Malwathu Oya) | 1.15 | 🟢 Normal | 0.000 |  |
| 2026-12-26 09:08:59 | Thawalama (Gin Ganga) | 1.80 | 🟢 Normal | -0.029 |  |
| 2026-12-26 09:07:34 | Padiyathalawa (Maduru Oya) | 1.85 | 🟢 Normal | -0.046 |  |
| 2026-12-26 09:07:31 | Putupaula (Kalu Ganga) | 0.67 | 🟢 Normal | -0.078 |  |
| 2026-12-26 09:05:57 | Norwood (Kelani Ganga) | 0.69 | 🟢 Normal | 0.000 |  |
| 2026-12-26 09:05:44 | Siyambalanduwa (Heda Oya) | 2.74 | 🟢 Normal | -0.168 |  |
| 2026-12-26 09:05:36 | Kalawellawa (Millakanda) (Kalu Ganga) | 3.19 | 🟢 Normal | 0.231 | 🔺 Rising |
| 2026-12-26 09:05:30 | Badalgama (Maha Oya) | 2.45 | 🟢 Normal | 0.019 | 🔺 Rising |
| 2026-12-26 09:05:26 | Moraketiya (Walawe Ganga) | 1.03 | 🟢 Normal | 0.000 |  |
| 2026-12-26 09:05:11 | Baddegama (Gin Ganga) | 2.19 | 🟢 Normal | -0.014 |  |
| 2026-12-26 09:05:10 | Thaldena (Mahaweli Ganga) | 1.11 | 🟢 Normal | -2.455 |  |
| 2026-12-26 09:05:04 | Holombuwa (Kelani Ganga) | 0.51 | 🟢 Normal | 0.000 |  |
| 2026-12-26 09:04:26 | Thaldena (Mahaweli Ganga) | 1.14 | 🟢 Normal | -2.455 |  |
| 2026-12-26 09:03:52 | Katharagama (Menik Ganga) | 0.30 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-26 09:03:47 | Hanwella (Kelani Ganga) | 0.94 | 🟢 Normal | -0.010 |  |
| 2026-12-26 09:03:30 | Thaldena (Mahaweli Ganga) | 1.17 | 🟢 Normal | -2.455 |  |
| 2026-12-26 09:03:26 | Nagalagam Street (Kelani Ganga) | 0.18 | 🟢 Normal | -0.033 |  |
| 2026-12-26 09:03:14 | Magura (Kalu Ganga) | 2.33 | 🟢 Normal | -0.128 |  |
| 2026-12-26 09:03:03 | Kithulgala (Kelani Ganga) | 1.21 | 🟢 Normal | -0.389 |  |
| 2026-12-26 09:03:00 | Urawa (Nilwala Ganga) | 0.90 | 🟢 Normal | -0.052 |  |
| 2026-12-26 09:02:56 | Dunamale (Aththanagalu Oya) | 0.95 | 🟢 Normal | 0.000 |  |
| 2026-12-26 09:02:43 | Thanamalwila (Kirindi Oya) | 1.41 | 🟢 Normal | -0.010 |  |
| 2026-12-26 09:02:42 | Pitabeddara (Nilwala Ganga) | 1.18 | 🟢 Normal | 0.000 |  |
| 2026-12-26 09:02:20 | Glencourse (Kelani Ganga) | 9.19 | 🟢 Normal | -0.011 |  |
| 2026-12-26 09:02:11 | Giriulla (Maha Oya) | 1.29 | 🟢 Normal | -0.010 |  |
| 2026-12-26 09:02:11 | Yaka Wewa (Ma Oya) | 0.55 | 🟢 Normal | -0.014 |  |
| 2026-12-26 09:02:08 | Ellagawa (Kalu Ganga) | 5.35 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-26 09:01:58 | Wellawaya (Kirindi Oya) | 1.31 | 🟢 Normal | -0.010 |  |
| 2026-12-26 09:01:55 | Nawalapitiya (Mahaweli Ganga) | 1.05 | 🟢 Normal | 0.000 |  |
| 2026-12-26 09:01:53 | Nakkala (Kumbukkan Oya) | 1.78 | 🟢 Normal | -0.030 |  |
| 2026-12-26 09:01:44 | Manampitiya (Mahaweli Ganga) | 3.97 | 🟡 Alert | 0.021 | 🔺 Rising |
| 2026-12-26 09:01:43 | Weraganthota (Mahaweli Ganga) | -0.48 | 🟢 Normal | -0.194 |  |
| 2026-12-26 09:01:23 | Peradeniya (Mahaweli Ganga) | 1.97 | 🟢 Normal | 0.041 | 🔺 Rising |
| 2026-12-26 09:01:19 | Horowpothana (Yan Oya) | 2.24 | 🟢 Normal | 0.000 |  |
| 2026-12-26 09:01:06 | Kuda Oya (Kirindi Oya) | 1.44 | 🟢 Normal | -0.016 |  |
| 2026-12-26 09:01:00 | Deraniyagala (Kelani Ganga) | 0.49 | 🟢 Normal | 0.062 | 🔺 Rising |
| 2026-12-26 09:00:54 | Moragaswewa (Deduru Oya) | 0.17 | 🟢 Normal | -1.014 |  |

## Latest by Station

*⌛ = Latest measurement is older than **24 hours**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-26 09:01:44 | Manampitiya (Mahaweli Ganga) | 3.97 | 🟡 Alert | 0.021 | 🔺 Rising |
| 2026-12-26 09:05:36 | Kalawellawa (Millakanda) (Kalu Ganga) | 3.19 | 🟢 Normal | 0.231 | 🔺 Rising |
| 2026-12-26 09:28:09 | Panadugama (Nilwala Ganga) | 4.27 | 🟢 Normal | 0.109 | 🔺 Rising |
| 2026-12-26 09:01:00 | Deraniyagala (Kelani Ganga) | 0.49 | 🟢 Normal | 0.062 | 🔺 Rising |
| 2026-12-26 09:01:23 | Peradeniya (Mahaweli Ganga) | 1.97 | 🟢 Normal | 0.041 | 🔺 Rising |
| 2026-12-26 09:05:30 | Badalgama (Maha Oya) | 2.45 | 🟢 Normal | 0.019 | 🔺 Rising |
| 2026-12-26 09:02:08 | Ellagawa (Kalu Ganga) | 5.35 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-26 09:03:52 | Katharagama (Menik Ganga) | 0.30 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-26 09:01:55 | Nawalapitiya (Mahaweli Ganga) | 1.05 | 🟢 Normal | 0.000 |  |
| 2026-12-26 09:01:19 | Horowpothana (Yan Oya) | 2.24 | 🟢 Normal | 0.000 |  |
| 2026-12-26 09:18:49 | Galgamuwa (Mee Oya) | 0.26 | 🟢 Normal | 0.000 |  |
| 2026-12-26 09:02:42 | Pitabeddara (Nilwala Ganga) | 1.18 | 🟢 Normal | 0.000 |  |
| 2026-12-26 09:05:57 | Norwood (Kelani Ganga) | 0.69 | 🟢 Normal | 0.000 |  |
| 2026-12-26 09:05:26 | Moraketiya (Walawe Ganga) | 1.03 | 🟢 Normal | 0.000 |  |
| 2026-12-26 09:02:56 | Dunamale (Aththanagalu Oya) | 0.95 | 🟢 Normal | 0.000 |  |
| 2026-12-26 09:05:04 | Holombuwa (Kelani Ganga) | 0.51 | 🟢 Normal | 0.000 |  |
| 2026-12-26 09:09:40 | Thanthirimale (Malwathu Oya) | 1.15 | 🟢 Normal | 0.000 |  |
| 2026-12-26 09:02:43 | Thanamalwila (Kirindi Oya) | 1.41 | 🟢 Normal | -0.010 |  |
| 2026-12-26 09:03:47 | Hanwella (Kelani Ganga) | 0.94 | 🟢 Normal | -0.010 |  |
| 2026-12-26 09:01:58 | Wellawaya (Kirindi Oya) | 1.31 | 🟢 Normal | -0.010 |  |
| 2026-12-26 09:02:11 | Giriulla (Maha Oya) | 1.29 | 🟢 Normal | -0.010 |  |
| 2026-12-26 09:02:20 | Glencourse (Kelani Ganga) | 9.19 | 🟢 Normal | -0.011 |  |
| 2026-12-26 09:05:11 | Baddegama (Gin Ganga) | 2.19 | 🟢 Normal | -0.014 |  |
| 2026-12-26 09:02:11 | Yaka Wewa (Ma Oya) | 0.55 | 🟢 Normal | -0.014 |  |
| 2026-12-26 09:01:06 | Kuda Oya (Kirindi Oya) | 1.44 | 🟢 Normal | -0.016 |  |
| 2026-12-26 09:08:59 | Thawalama (Gin Ganga) | 1.80 | 🟢 Normal | -0.029 |  |
| 2026-12-26 09:01:53 | Nakkala (Kumbukkan Oya) | 1.78 | 🟢 Normal | -0.030 |  |
| 2026-12-26 09:03:26 | Nagalagam Street (Kelani Ganga) | 0.18 | 🟢 Normal | -0.033 |  |
| 2026-12-26 09:07:34 | Padiyathalawa (Maduru Oya) | 1.85 | 🟢 Normal | -0.046 |  |
| 2026-12-26 09:03:00 | Urawa (Nilwala Ganga) | 0.90 | 🟢 Normal | -0.052 |  |
| 2026-12-26 09:09:44 | Rathnapura (Kalu Ganga) | 1.71 | 🟢 Normal | -0.055 |  |
| 2026-12-26 09:07:31 | Putupaula (Kalu Ganga) | 0.67 | 🟢 Normal | -0.078 |  |
| 2026-12-26 09:18:00 | Thalgahagoda (Nilwala Ganga) | 1.06 | 🟢 Normal | -0.089 |  |
| 2026-12-26 09:03:14 | Magura (Kalu Ganga) | 2.33 | 🟢 Normal | -0.128 |  |
| 2026-12-26 09:05:44 | Siyambalanduwa (Heda Oya) | 2.74 | 🟢 Normal | -0.168 |  |
| 2026-12-26 09:01:43 | Weraganthota (Mahaweli Ganga) | -0.48 | 🟢 Normal | -0.194 |  |
| 2026-12-26 09:03:03 | Kithulgala (Kelani Ganga) | 1.21 | 🟢 Normal | -0.389 |  |
| 2026-12-26 09:00:54 | Moragaswewa (Deduru Oya) | 0.17 | 🟢 Normal | -1.014 |  |
| 2026-12-26 09:05:10 | Thaldena (Mahaweli Ganga) | 1.11 | 🟢 Normal | -2.455 |  |

## River Water Level Charts by Station

### Manampitiya (Mahaweli Ganga)

![Manampitiya](images/stations/manampitiya.png)

### Kalawellawa (Millakanda) (Kalu Ganga)

![Kalawellawa (Millakanda)](images/stations/kalawellawa-(millakanda).png)

### Panadugama (Nilwala Ganga)

![Panadugama](images/stations/panadugama.png)

### Deraniyagala (Kelani Ganga)

![Deraniyagala](images/stations/deraniyagala.png)

### Peradeniya (Mahaweli Ganga)

![Peradeniya](images/stations/peradeniya.png)

### Badalgama (Maha Oya)

![Badalgama](images/stations/badalgama.png)

### Ellagawa (Kalu Ganga)

![Ellagawa](images/stations/ellagawa.png)

### Katharagama (Menik Ganga)

![Katharagama](images/stations/katharagama.png)

### Nawalapitiya (Mahaweli Ganga)

![Nawalapitiya](images/stations/nawalapitiya.png)

### Horowpothana (Yan Oya)

![Horowpothana](images/stations/horowpothana.png)

### Galgamuwa (Mee Oya)

![Galgamuwa](images/stations/galgamuwa.png)

### Pitabeddara (Nilwala Ganga)

![Pitabeddara](images/stations/pitabeddara.png)

### Norwood (Kelani Ganga)

![Norwood](images/stations/norwood.png)

### Moraketiya (Walawe Ganga)

![Moraketiya](images/stations/moraketiya.png)

### Dunamale (Aththanagalu Oya)

![Dunamale](images/stations/dunamale.png)

### Holombuwa (Kelani Ganga)

![Holombuwa](images/stations/holombuwa.png)

### Thanthirimale (Malwathu Oya)

![Thanthirimale](images/stations/thanthirimale.png)

### Thanamalwila (Kirindi Oya)

![Thanamalwila](images/stations/thanamalwila.png)

### Hanwella (Kelani Ganga)

![Hanwella](images/stations/hanwella.png)

### Wellawaya (Kirindi Oya)

![Wellawaya](images/stations/wellawaya.png)

### Giriulla (Maha Oya)

![Giriulla](images/stations/giriulla.png)

### Glencourse (Kelani Ganga)

![Glencourse](images/stations/glencourse.png)

### Baddegama (Gin Ganga)

![Baddegama](images/stations/baddegama.png)

### Yaka Wewa (Ma Oya)

![Yaka Wewa](images/stations/yaka-wewa.png)

### Kuda Oya (Kirindi Oya)

![Kuda Oya](images/stations/kuda-oya.png)

### Thawalama (Gin Ganga)

![Thawalama](images/stations/thawalama.png)

### Nakkala (Kumbukkan Oya)

![Nakkala](images/stations/nakkala.png)

### Nagalagam Street (Kelani Ganga)

![Nagalagam Street](images/stations/nagalagam-street.png)

### Padiyathalawa (Maduru Oya)

![Padiyathalawa](images/stations/padiyathalawa.png)

### Urawa (Nilwala Ganga)

![Urawa](images/stations/urawa.png)

### Rathnapura (Kalu Ganga)

![Rathnapura](images/stations/rathnapura.png)

### Putupaula (Kalu Ganga)

![Putupaula](images/stations/putupaula.png)

### Thalgahagoda (Nilwala Ganga)

![Thalgahagoda](images/stations/thalgahagoda.png)

### Magura (Kalu Ganga)

![Magura](images/stations/magura.png)

### Siyambalanduwa (Heda Oya)

![Siyambalanduwa](images/stations/siyambalanduwa.png)

### Weraganthota (Mahaweli Ganga)

![Weraganthota](images/stations/weraganthota.png)

### Kithulgala (Kelani Ganga)

![Kithulgala](images/stations/kithulgala.png)

### Moragaswewa (Deduru Oya)

![Moragaswewa](images/stations/moragaswewa.png)

### Thaldena (Mahaweli Ganga)

![Thaldena](images/stations/thaldena.png)

![Maintainer](https://img.shields.io/badge/maintainer-nuuuwan-red)
![MadeWith](https://img.shields.io/badge/made_with-python-blue)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)