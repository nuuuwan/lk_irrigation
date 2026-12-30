# lk_irrigation 🇱🇰

![Status: Live](https://img.shields.io/badge/status-live-brightgreen)
![LastUpdated](https://img.shields.io/badge/last_updated-2026--12--31_03:22:28-green)

Realtime Data about *River Water Levels* in Sri Lanka, from the [Irrigation Deptartment](https://www.irrigation.gov.lk)'s [Hydrology and Disaster Management](https://www.irrigation.gov.lk/web/index.php?option=com_content&view=article&id=27&Itemid=128&lang=en) Division.

- [Complete Dataset](data/rwlds) with **357,167 measurements** from **39** stations.
- [Scrape and load logic](src/lk_irrigation/rwld/RiverWaterLevelDataLoadMixin.py)
- [Original Data source](https://www.arcgis.com/apps/dashboards/2cffe83c9ff5497d97375498bdf3ff38)

🇱🇰 River water alerts: 🟡 Moraketiya — Alert; 🟡 Manampitiya — Alert
Source: Sri Lanka Irrigation Department https://www.irrigation.gov.lk
Repo: https://github.com/nuuuwan/lk_irrigation
## River Water Level Map

![River Water Level Map](images/map.png)

## Latest measurements

*There were **35** measurements in the last **1 hour**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-31 03:22:28 | Rathnapura (Kalu Ganga) | 2.22 | 🟢 Normal | -0.079 |  |
| 2026-12-31 03:16:53 | Horowpothana (Yan Oya) | 3.14 | 🟢 Normal | 0.000 |  |
| 2026-12-31 03:13:12 | Urawa (Nilwala Ganga) | 0.61 | 🟢 Normal | 0.000 |  |
| 2026-12-31 03:13:12 | Baddegama (Gin Ganga) | 2.20 | 🟢 Normal | 3.913 | 🔺 Rising |
| 2026-12-31 03:13:10 | Kalawellawa (Millakanda) (Kalu Ganga) | 2.62 | 🟢 Normal | 2.143 | 🔺 Rising |
| 2026-12-31 03:12:26 | Baddegama (Gin Ganga) | 2.15 | 🟢 Normal | 3.913 | 🔺 Rising |
| 2026-12-31 03:12:16 | Nagalagam Street (Kelani Ganga) | 0.24 | 🟢 Normal | -0.014 |  |
| 2026-12-31 03:11:51 | Deraniyagala (Kelani Ganga) | 0.65 | 🟢 Normal | 0.534 | 🔺 Rising |
| 2026-12-31 03:10:22 | Kalawellawa (Millakanda) (Kalu Ganga) | 2.52 | 🟢 Normal | 2.143 | 🔺 Rising |
| 2026-12-31 03:09:19 | Holombuwa (Kelani Ganga) | 0.48 | 🟢 Normal | -0.009 |  |
| 2026-12-31 03:07:58 | Magura (Kalu Ganga) | 2.35 | 🟢 Normal | 0.018 | 🔺 Rising |
| 2026-12-31 03:07:35 | Thalgahagoda (Nilwala Ganga) | 0.48 | 🟢 Normal | -0.027 |  |
| 2026-12-31 03:06:34 | Kuda Oya (Kirindi Oya) | 1.65 | 🟢 Normal | 0.009 | 🔺 Rising |
| 2026-12-31 03:06:26 | Thaldena (Mahaweli Ganga) | 1.09 | 🟢 Normal | -36.000 |  |
| 2026-12-31 03:06:25 | Thaldena (Mahaweli Ganga) | 1.10 | 🟢 Normal | -36.000 |  |
| 2026-12-31 03:05:37 | Thawalama (Gin Ganga) | 2.06 | 🟢 Normal | -0.108 |  |
| 2026-12-31 03:04:19 | Hanwella (Kelani Ganga) | 1.12 | 🟢 Normal | 0.019 | 🔺 Rising |
| 2026-12-31 03:04:18 | Wellawaya (Kirindi Oya) | 1.48 | 🟢 Normal | 0.000 |  |
| 2026-12-31 03:04:12 | Padiyathalawa (Maduru Oya) | 1.44 | 🟢 Normal | 0.000 |  |
| 2026-12-31 03:04:11 | Siyambalanduwa (Heda Oya) | 1.69 | 🟢 Normal | -0.021 |  |
| 2026-12-31 03:03:54 | Nakkala (Kumbukkan Oya) | 1.70 | 🟢 Normal | 0.029 | 🔺 Rising |
| 2026-12-31 03:03:52 | Badalgama (Maha Oya) | 2.42 | 🟢 Normal | -0.030 |  |
| 2026-12-31 03:03:51 | Norwood (Kelani Ganga) | 0.85 | 🟢 Normal | -0.020 |  |
| 2026-12-31 03:03:29 | Kithulgala (Kelani Ganga) | 1.20 | 🟢 Normal | 0.000 |  |
| 2026-12-31 03:03:21 | Glencourse (Kelani Ganga) | 9.55 | 🟢 Normal | 0.000 |  |
| 2026-12-31 03:03:04 | Dunamale (Aththanagalu Oya) | 1.08 | 🟢 Normal | -0.030 |  |
| 2026-12-31 03:02:43 | Manampitiya (Mahaweli Ganga) | 3.40 | 🟡 Alert | 0.000 |  |
| 2026-12-31 03:02:30 | Katharagama (Menik Ganga) | 0.40 | 🟢 Normal | -0.065 |  |
| 2026-12-31 03:01:56 | Yaka Wewa (Ma Oya) | 0.61 | 🟢 Normal | 0.000 |  |
| 2026-12-31 03:01:55 | Moraketiya (Walawe Ganga) | 3.18 | 🟡 Alert | 0.000 |  |
| 2026-12-31 03:01:55 | Moragaswewa (Deduru Oya) | 0.98 | 🟢 Normal | 0.000 |  |
| 2026-12-31 03:01:32 | Thanamalwila (Kirindi Oya) | 1.69 | 🟢 Normal | -0.040 |  |
| 2026-12-31 03:01:30 | Peradeniya (Mahaweli Ganga) | 2.04 | 🟢 Normal | -0.022 |  |
| 2026-12-31 03:01:26 | Nawalapitiya (Mahaweli Ganga) | 1.07 | 🟢 Normal | -0.010 |  |
| 2026-12-31 03:01:21 | Ellagawa (Kalu Ganga) | 5.71 | 🟢 Normal | 0.010 | 🔺 Rising |

## Latest by Station

*⌛ = Latest measurement is older than **24 hours**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-31 03:01:55 | Moraketiya (Walawe Ganga) | 3.18 | 🟡 Alert | 0.000 |  |
| 2026-12-31 03:02:43 | Manampitiya (Mahaweli Ganga) | 3.40 | 🟡 Alert | 0.000 |  |
| 2026-12-31 03:13:12 | Baddegama (Gin Ganga) | 2.20 | 🟢 Normal | 3.913 | 🔺 Rising |
| 2026-12-31 03:13:10 | Kalawellawa (Millakanda) (Kalu Ganga) | 2.62 | 🟢 Normal | 2.143 | 🔺 Rising |
| 2026-12-31 03:11:51 | Deraniyagala (Kelani Ganga) | 0.65 | 🟢 Normal | 0.534 | 🔺 Rising |
| 2026-12-31 02:21:42 | Panadugama (Nilwala Ganga) | 3.34 | 🟢 Normal | 0.108 | 🔺 Rising |
| 2026-12-30 18:04:20 | Weraganthota (Mahaweli Ganga) | 0.59 | 🟢 Normal | 0.103 | 🔺 Rising |
| 2026-12-31 03:03:54 | Nakkala (Kumbukkan Oya) | 1.70 | 🟢 Normal | 0.029 | 🔺 Rising |
| 2026-12-31 02:38:07 | Putupaula (Kalu Ganga) | 0.67 | 🟢 Normal | 0.028 | 🔺 Rising |
| 2026-12-31 03:04:19 | Hanwella (Kelani Ganga) | 1.12 | 🟢 Normal | 0.019 | 🔺 Rising |
| 2026-12-31 03:07:58 | Magura (Kalu Ganga) | 2.35 | 🟢 Normal | 0.018 | 🔺 Rising |
| 2026-12-31 03:01:21 | Ellagawa (Kalu Ganga) | 5.71 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-31 03:06:34 | Kuda Oya (Kirindi Oya) | 1.65 | 🟢 Normal | 0.009 | 🔺 Rising |
| 2026-12-31 03:03:29 | Kithulgala (Kelani Ganga) | 1.20 | 🟢 Normal | 0.000 |  |
| 2026-12-31 03:04:18 | Wellawaya (Kirindi Oya) | 1.48 | 🟢 Normal | 0.000 |  |
| 2026-12-31 03:01:55 | Moragaswewa (Deduru Oya) | 0.98 | 🟢 Normal | 0.000 |  |
| 2026-12-31 03:01:56 | Yaka Wewa (Ma Oya) | 0.61 | 🟢 Normal | 0.000 |  |
| 2026-12-31 03:16:53 | Horowpothana (Yan Oya) | 3.14 | 🟢 Normal | 0.000 |  |
| 2026-12-31 01:20:48 | Pitabeddara (Nilwala Ganga) | 1.13 | 🟢 Normal | 0.000 |  |
| 2026-12-31 03:04:12 | Padiyathalawa (Maduru Oya) | 1.44 | 🟢 Normal | 0.000 |  |
| 2026-12-31 03:03:21 | Glencourse (Kelani Ganga) | 9.55 | 🟢 Normal | 0.000 |  |
| 2026-12-31 03:13:12 | Urawa (Nilwala Ganga) | 0.61 | 🟢 Normal | 0.000 |  |
| 2026-12-31 03:09:19 | Holombuwa (Kelani Ganga) | 0.48 | 🟢 Normal | -0.009 |  |
| 2026-12-31 03:01:26 | Nawalapitiya (Mahaweli Ganga) | 1.07 | 🟢 Normal | -0.010 |  |
| 2026-12-31 03:12:16 | Nagalagam Street (Kelani Ganga) | 0.24 | 🟢 Normal | -0.014 |  |
| 2026-12-31 03:03:51 | Norwood (Kelani Ganga) | 0.85 | 🟢 Normal | -0.020 |  |
| 2026-12-31 01:01:14 | Giriulla (Maha Oya) | 1.19 | 🟢 Normal | -0.020 |  |
| 2026-12-31 03:04:11 | Siyambalanduwa (Heda Oya) | 1.69 | 🟢 Normal | -0.021 |  |
| 2026-12-30 18:01:10 | Thanthirimale (Malwathu Oya) | 1.47 | 🟢 Normal | -0.021 |  |
| 2026-12-31 03:01:30 | Peradeniya (Mahaweli Ganga) | 2.04 | 🟢 Normal | -0.022 |  |
| 2026-12-31 03:07:35 | Thalgahagoda (Nilwala Ganga) | 0.48 | 🟢 Normal | -0.027 |  |
| 2026-12-31 03:03:52 | Badalgama (Maha Oya) | 2.42 | 🟢 Normal | -0.030 |  |
| 2026-12-31 03:03:04 | Dunamale (Aththanagalu Oya) | 1.08 | 🟢 Normal | -0.030 |  |
| 2026-12-31 03:01:32 | Thanamalwila (Kirindi Oya) | 1.69 | 🟢 Normal | -0.040 |  |
| 2026-12-30 17:05:29 | Galgamuwa (Mee Oya) | 0.56 | 🟢 Normal | -0.060 |  |
| 2026-12-31 03:02:30 | Katharagama (Menik Ganga) | 0.40 | 🟢 Normal | -0.065 |  |
| 2026-12-31 03:22:28 | Rathnapura (Kalu Ganga) | 2.22 | 🟢 Normal | -0.079 |  |
| 2026-12-31 03:05:37 | Thawalama (Gin Ganga) | 2.06 | 🟢 Normal | -0.108 |  |
| 2026-12-31 03:06:26 | Thaldena (Mahaweli Ganga) | 1.09 | 🟢 Normal | -36.000 |  |

## River Water Level Charts by Station

### Moraketiya (Walawe Ganga)

![Moraketiya](images/stations/moraketiya.png)

### Manampitiya (Mahaweli Ganga)

![Manampitiya](images/stations/manampitiya.png)

### Baddegama (Gin Ganga)

![Baddegama](images/stations/baddegama.png)

### Kalawellawa (Millakanda) (Kalu Ganga)

![Kalawellawa (Millakanda)](images/stations/kalawellawa-(millakanda).png)

### Deraniyagala (Kelani Ganga)

![Deraniyagala](images/stations/deraniyagala.png)

### Panadugama (Nilwala Ganga)

![Panadugama](images/stations/panadugama.png)

### Weraganthota (Mahaweli Ganga)

![Weraganthota](images/stations/weraganthota.png)

### Nakkala (Kumbukkan Oya)

![Nakkala](images/stations/nakkala.png)

### Putupaula (Kalu Ganga)

![Putupaula](images/stations/putupaula.png)

### Hanwella (Kelani Ganga)

![Hanwella](images/stations/hanwella.png)

### Magura (Kalu Ganga)

![Magura](images/stations/magura.png)

### Ellagawa (Kalu Ganga)

![Ellagawa](images/stations/ellagawa.png)

### Kuda Oya (Kirindi Oya)

![Kuda Oya](images/stations/kuda-oya.png)

### Kithulgala (Kelani Ganga)

![Kithulgala](images/stations/kithulgala.png)

### Wellawaya (Kirindi Oya)

![Wellawaya](images/stations/wellawaya.png)

### Moragaswewa (Deduru Oya)

![Moragaswewa](images/stations/moragaswewa.png)

### Yaka Wewa (Ma Oya)

![Yaka Wewa](images/stations/yaka-wewa.png)

### Horowpothana (Yan Oya)

![Horowpothana](images/stations/horowpothana.png)

### Pitabeddara (Nilwala Ganga)

![Pitabeddara](images/stations/pitabeddara.png)

### Padiyathalawa (Maduru Oya)

![Padiyathalawa](images/stations/padiyathalawa.png)

### Glencourse (Kelani Ganga)

![Glencourse](images/stations/glencourse.png)

### Urawa (Nilwala Ganga)

![Urawa](images/stations/urawa.png)

### Holombuwa (Kelani Ganga)

![Holombuwa](images/stations/holombuwa.png)

### Nawalapitiya (Mahaweli Ganga)

![Nawalapitiya](images/stations/nawalapitiya.png)

### Nagalagam Street (Kelani Ganga)

![Nagalagam Street](images/stations/nagalagam-street.png)

### Norwood (Kelani Ganga)

![Norwood](images/stations/norwood.png)

### Giriulla (Maha Oya)

![Giriulla](images/stations/giriulla.png)

### Siyambalanduwa (Heda Oya)

![Siyambalanduwa](images/stations/siyambalanduwa.png)

### Thanthirimale (Malwathu Oya)

![Thanthirimale](images/stations/thanthirimale.png)

### Peradeniya (Mahaweli Ganga)

![Peradeniya](images/stations/peradeniya.png)

### Thalgahagoda (Nilwala Ganga)

![Thalgahagoda](images/stations/thalgahagoda.png)

### Badalgama (Maha Oya)

![Badalgama](images/stations/badalgama.png)

### Dunamale (Aththanagalu Oya)

![Dunamale](images/stations/dunamale.png)

### Thanamalwila (Kirindi Oya)

![Thanamalwila](images/stations/thanamalwila.png)

### Galgamuwa (Mee Oya)

![Galgamuwa](images/stations/galgamuwa.png)

### Katharagama (Menik Ganga)

![Katharagama](images/stations/katharagama.png)

### Rathnapura (Kalu Ganga)

![Rathnapura](images/stations/rathnapura.png)

### Thawalama (Gin Ganga)

![Thawalama](images/stations/thawalama.png)

### Thaldena (Mahaweli Ganga)

![Thaldena](images/stations/thaldena.png)

![Maintainer](https://img.shields.io/badge/maintainer-nuuuwan-red)
![MadeWith](https://img.shields.io/badge/made_with-python-blue)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)