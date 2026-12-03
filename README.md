# lk_irrigation 🇱🇰

![Status: Live](https://img.shields.io/badge/status-live-brightgreen)
![LastUpdated](https://img.shields.io/badge/last_updated-2026--12--04_03:04:31-green)

Realtime Data about *River Water Levels* in Sri Lanka, from the [Irrigation Deptartment](https://www.irrigation.gov.lk)'s [Hydrology and Disaster Management](https://www.irrigation.gov.lk/web/index.php?option=com_content&view=article&id=27&Itemid=128&lang=en) Division.

- [Complete Dataset](data/rwlds) with **332,959 measurements** from **39** stations.
- [Scrape and load logic](src/lk_irrigation/rwld/RiverWaterLevelDataLoadMixin.py)
- [Original Data source](https://www.arcgis.com/apps/dashboards/2cffe83c9ff5497d97375498bdf3ff38)

🇱🇰 River water alerts: 🟡 Magura — Alert; 🟡 Kalawellawa (Millakanda) — Alert; 🟡 Thalgahagoda — Alert; 🟡 Panadugama — Alert
Source: Sri Lanka Irrigation Department https://www.irrigation.gov.lk
Repo: https://github.com/nuuuwan/lk_irrigation
## River Water Level Map

![River Water Level Map](images/map.png)

## Latest measurements

*There were **25** measurements in the last **1 hour**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-04 03:04:31 | Badalgama (Maha Oya) | 3.23 | 🟢 Normal | -0.011 |  |
| 2026-12-04 03:04:30 | Kalawellawa (Millakanda) (Kalu Ganga) | 5.10 | 🟡 Alert | 0.923 | 🔺 Rising |
| 2026-12-04 03:04:23 | Kuda Oya (Kirindi Oya) | 1.63 | 🟢 Normal | 0.000 |  |
| 2026-12-04 03:04:21 | Nakkala (Kumbukkan Oya) | 1.84 | 🟢 Normal | -0.143 |  |
| 2026-12-04 03:04:14 | Nawalapitiya (Mahaweli Ganga) | 1.28 | 🟢 Normal | -0.031 |  |
| 2026-12-04 03:04:02 | Pitabeddara (Nilwala Ganga) | 1.60 | 🟢 Normal | -0.090 |  |
| 2026-12-04 03:03:51 | Kalawellawa (Millakanda) (Kalu Ganga) | 5.09 | 🟡 Alert | 0.923 | 🔺 Rising |
| 2026-12-04 03:03:49 | Siyambalanduwa (Heda Oya) | 1.48 | 🟢 Normal | -0.068 |  |
| 2026-12-04 03:03:48 | Thaldena (Mahaweli Ganga) | 0.76 | 🟢 Normal | -0.041 |  |
| 2026-12-04 03:03:39 | Norwood (Kelani Ganga) | 0.83 | 🟢 Normal | -0.005 |  |
| 2026-12-04 03:03:15 | Giriulla (Maha Oya) | 2.18 | 🟢 Normal | -0.083 |  |
| 2026-12-04 03:03:08 | Kithulgala (Kelani Ganga) | 1.69 | 🟢 Normal | 0.000 |  |
| 2026-12-04 03:02:39 | Kalawellawa (Millakanda) (Kalu Ganga) | 5.60 | 🟡 Alert | 0.923 | 🔺 Rising |
| 2026-12-04 03:02:26 | Peradeniya (Mahaweli Ganga) | 2.58 | 🟢 Normal | -0.171 |  |
| 2026-12-04 03:02:06 | Moragaswewa (Deduru Oya) | 1.58 | 🟢 Normal | 0.060 | 🔺 Rising |
| 2026-12-04 03:02:05 | Glencourse (Kelani Ganga) | 10.89 | 🟢 Normal | -0.098 |  |
| 2026-12-04 03:01:42 | Horowpothana (Yan Oya) | 3.87 | 🟢 Normal | -108.000 |  |
| 2026-12-04 03:01:41 | Horowpothana (Yan Oya) | 3.90 | 🟢 Normal | -108.000 |  |
| 2026-12-04 03:01:14 | Ellagawa (Kalu Ganga) | 5.73 | 🟢 Normal | 0.040 | 🔺 Rising |
| 2026-12-04 03:01:08 | Panadugama (Nilwala Ganga) | 5.19 | 🟡 Alert | -0.071 |  |
| 2026-12-04 02:40:27 | Putupaula (Kalu Ganga) | 1.55 | 🟢 Normal | -0.045 |  |
| 2026-12-04 02:30:31 | Pitabeddara (Nilwala Ganga) | 1.65 | 🟢 Normal | -0.090 |  |
| 2026-12-04 02:27:34 | Panadugama (Nilwala Ganga) | 5.23 | 🟡 Alert | -0.071 |  |
| 2026-12-04 02:24:42 | Wellawaya (Kirindi Oya) | 1.31 | 🟢 Normal | -0.014 |  |
| 2026-12-04 02:23:54 | Peradeniya (Mahaweli Ganga) | 2.69 | 🟢 Normal | -0.171 |  |

## Latest by Station

*⌛ = Latest measurement is older than **24 hours**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-04 00:16:30 | Magura (Kalu Ganga) | 4.87 | 🟡 Alert | 432.000 | 🔺 Rising |
| 2026-12-04 03:04:30 | Kalawellawa (Millakanda) (Kalu Ganga) | 5.10 | 🟡 Alert | 0.923 | 🔺 Rising |
| 2026-12-04 02:00:35 | Thalgahagoda (Nilwala Ganga) | 1.48 | 🟡 Alert | 0.034 | 🔺 Rising |
| 2026-12-04 03:01:08 | Panadugama (Nilwala Ganga) | 5.19 | 🟡 Alert | -0.071 |  |
| 2026-12-04 02:00:20 | Moraketiya (Walawe Ganga) | 1.70 | 🟢 Normal | 0.107 | 🔺 Rising |
| 2026-12-04 02:04:29 | Baddegama (Gin Ganga) | 2.85 | 🟢 Normal | 0.073 | 🔺 Rising |
| 2026-12-04 02:05:06 | Manampitiya (Mahaweli Ganga) | 2.60 | 🟢 Normal | 0.061 | 🔺 Rising |
| 2026-12-04 03:02:06 | Moragaswewa (Deduru Oya) | 1.58 | 🟢 Normal | 0.060 | 🔺 Rising |
| 2026-12-04 02:03:07 | Yaka Wewa (Ma Oya) | 1.16 | 🟢 Normal | 0.059 | 🔺 Rising |
| 2026-12-04 03:01:14 | Ellagawa (Kalu Ganga) | 5.73 | 🟢 Normal | 0.040 | 🔺 Rising |
| 2026-12-03 18:00:08 | Weraganthota (Mahaweli Ganga) | -1.58 | 🟢 Normal | 0.021 | 🔺 Rising |
| 2026-12-04 02:12:10 | Thanamalwila (Kirindi Oya) | 1.33 | 🟢 Normal | 0.009 | 🔺 Rising |
| 2026-12-04 03:03:08 | Kithulgala (Kelani Ganga) | 1.69 | 🟢 Normal | 0.000 |  |
| 2026-12-03 18:04:44 | Galgamuwa (Mee Oya) | 0.39 | 🟢 Normal | 0.000 |  |
| 2026-12-04 02:05:53 | Padiyathalawa (Maduru Oya) | 1.10 | 🟢 Normal | 0.000 |  |
| 2026-12-04 02:03:11 | Dunamale (Aththanagalu Oya) | 3.20 | 🟢 Normal | 0.000 |  |
| 2026-12-04 02:12:09 | Katharagama (Menik Ganga) | 0.02 | 🟢 Normal | 0.000 |  |
| 2026-12-04 02:05:35 | Holombuwa (Kelani Ganga) | 0.95 | 🟢 Normal | 0.000 |  |
| 2026-12-04 03:04:23 | Kuda Oya (Kirindi Oya) | 1.63 | 🟢 Normal | 0.000 |  |
| 2026-12-04 03:03:39 | Norwood (Kelani Ganga) | 0.83 | 🟢 Normal | -0.005 |  |
| 2026-12-04 03:04:31 | Badalgama (Maha Oya) | 3.23 | 🟢 Normal | -0.011 |  |
| 2026-12-04 02:14:47 | Rathnapura (Kalu Ganga) | 2.32 | 🟢 Normal | -0.012 |  |
| 2026-12-04 02:24:42 | Wellawaya (Kirindi Oya) | 1.31 | 🟢 Normal | -0.014 |  |
| 2026-12-04 02:13:06 | Urawa (Nilwala Ganga) | 1.07 | 🟢 Normal | -0.015 |  |
| 2026-12-04 02:04:14 | Hanwella (Kelani Ganga) | 3.08 | 🟢 Normal | -0.020 |  |
| 2026-12-04 01:04:55 | Deraniyagala (Kelani Ganga) | 0.83 | 🟢 Normal | -0.030 |  |
| 2026-12-04 03:04:14 | Nawalapitiya (Mahaweli Ganga) | 1.28 | 🟢 Normal | -0.031 |  |
| 2026-12-04 03:03:48 | Thaldena (Mahaweli Ganga) | 0.76 | 🟢 Normal | -0.041 |  |
| 2026-12-04 02:40:27 | Putupaula (Kalu Ganga) | 1.55 | 🟢 Normal | -0.045 |  |
| 2026-12-04 03:03:49 | Siyambalanduwa (Heda Oya) | 1.48 | 🟢 Normal | -0.068 |  |
| 2026-12-04 03:03:15 | Giriulla (Maha Oya) | 2.18 | 🟢 Normal | -0.083 |  |
| 2026-12-04 03:04:02 | Pitabeddara (Nilwala Ganga) | 1.60 | 🟢 Normal | -0.090 |  |
| 2026-12-04 02:01:50 | Nagalagam Street (Kelani Ganga) | 0.64 | 🟢 Normal | -0.093 |  |
| 2026-12-04 03:02:05 | Glencourse (Kelani Ganga) | 10.89 | 🟢 Normal | -0.098 |  |
| 2026-12-03 18:03:03 | Thanthirimale (Malwathu Oya) | 2.32 | 🟢 Normal | -0.142 |  |
| 2026-12-04 03:04:21 | Nakkala (Kumbukkan Oya) | 1.84 | 🟢 Normal | -0.143 |  |
| 2026-12-04 03:02:26 | Peradeniya (Mahaweli Ganga) | 2.58 | 🟢 Normal | -0.171 |  |
| 2026-12-04 02:02:26 | Thawalama (Gin Ganga) | 3.63 | 🟢 Normal | -0.371 |  |
| 2026-12-04 03:01:42 | Horowpothana (Yan Oya) | 3.87 | 🟢 Normal | -108.000 |  |

## River Water Level Charts by Station

### Magura (Kalu Ganga)

![Magura](images/stations/magura.png)

### Kalawellawa (Millakanda) (Kalu Ganga)

![Kalawellawa (Millakanda)](images/stations/kalawellawa-(millakanda).png)

### Thalgahagoda (Nilwala Ganga)

![Thalgahagoda](images/stations/thalgahagoda.png)

### Panadugama (Nilwala Ganga)

![Panadugama](images/stations/panadugama.png)

### Moraketiya (Walawe Ganga)

![Moraketiya](images/stations/moraketiya.png)

### Baddegama (Gin Ganga)

![Baddegama](images/stations/baddegama.png)

### Manampitiya (Mahaweli Ganga)

![Manampitiya](images/stations/manampitiya.png)

### Moragaswewa (Deduru Oya)

![Moragaswewa](images/stations/moragaswewa.png)

### Yaka Wewa (Ma Oya)

![Yaka Wewa](images/stations/yaka-wewa.png)

### Ellagawa (Kalu Ganga)

![Ellagawa](images/stations/ellagawa.png)

### Weraganthota (Mahaweli Ganga)

![Weraganthota](images/stations/weraganthota.png)

### Thanamalwila (Kirindi Oya)

![Thanamalwila](images/stations/thanamalwila.png)

### Kithulgala (Kelani Ganga)

![Kithulgala](images/stations/kithulgala.png)

### Galgamuwa (Mee Oya)

![Galgamuwa](images/stations/galgamuwa.png)

### Padiyathalawa (Maduru Oya)

![Padiyathalawa](images/stations/padiyathalawa.png)

### Dunamale (Aththanagalu Oya)

![Dunamale](images/stations/dunamale.png)

### Katharagama (Menik Ganga)

![Katharagama](images/stations/katharagama.png)

### Holombuwa (Kelani Ganga)

![Holombuwa](images/stations/holombuwa.png)

### Kuda Oya (Kirindi Oya)

![Kuda Oya](images/stations/kuda-oya.png)

### Norwood (Kelani Ganga)

![Norwood](images/stations/norwood.png)

### Badalgama (Maha Oya)

![Badalgama](images/stations/badalgama.png)

### Rathnapura (Kalu Ganga)

![Rathnapura](images/stations/rathnapura.png)

### Wellawaya (Kirindi Oya)

![Wellawaya](images/stations/wellawaya.png)

### Urawa (Nilwala Ganga)

![Urawa](images/stations/urawa.png)

### Hanwella (Kelani Ganga)

![Hanwella](images/stations/hanwella.png)

### Deraniyagala (Kelani Ganga)

![Deraniyagala](images/stations/deraniyagala.png)

### Nawalapitiya (Mahaweli Ganga)

![Nawalapitiya](images/stations/nawalapitiya.png)

### Thaldena (Mahaweli Ganga)

![Thaldena](images/stations/thaldena.png)

### Putupaula (Kalu Ganga)

![Putupaula](images/stations/putupaula.png)

### Siyambalanduwa (Heda Oya)

![Siyambalanduwa](images/stations/siyambalanduwa.png)

### Giriulla (Maha Oya)

![Giriulla](images/stations/giriulla.png)

### Pitabeddara (Nilwala Ganga)

![Pitabeddara](images/stations/pitabeddara.png)

### Nagalagam Street (Kelani Ganga)

![Nagalagam Street](images/stations/nagalagam-street.png)

### Glencourse (Kelani Ganga)

![Glencourse](images/stations/glencourse.png)

### Thanthirimale (Malwathu Oya)

![Thanthirimale](images/stations/thanthirimale.png)

### Nakkala (Kumbukkan Oya)

![Nakkala](images/stations/nakkala.png)

### Peradeniya (Mahaweli Ganga)

![Peradeniya](images/stations/peradeniya.png)

### Thawalama (Gin Ganga)

![Thawalama](images/stations/thawalama.png)

### Horowpothana (Yan Oya)

![Horowpothana](images/stations/horowpothana.png)

![Maintainer](https://img.shields.io/badge/maintainer-nuuuwan-red)
![MadeWith](https://img.shields.io/badge/made_with-python-blue)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)