# lk_irrigation 🇱🇰

![Status: Live](https://img.shields.io/badge/status-live-brightgreen)
![LastUpdated](https://img.shields.io/badge/last_updated-2026--11--30_22:27:56-green)

Realtime Data about *River Water Levels* in Sri Lanka, from the [Irrigation Deptartment](https://www.irrigation.gov.lk)'s [Hydrology and Disaster Management](https://www.irrigation.gov.lk/web/index.php?option=com_content&view=article&id=27&Itemid=128&lang=en) Division.

- [Complete Dataset](data/rwlds) with **330,125 measurements** from **39** stations.
- [Scrape and load logic](src/lk_irrigation/rwld/RiverWaterLevelDataLoadMixin.py)
- [Original Data source](https://www.arcgis.com/apps/dashboards/2cffe83c9ff5497d97375498bdf3ff38)

🇱🇰 River water alerts: 🟡 Thalgahagoda — Alert; 🟡 Panadugama — Alert
Source: Sri Lanka Irrigation Department https://www.irrigation.gov.lk
Repo: https://github.com/nuuuwan/lk_irrigation
## River Water Level Map

![River Water Level Map](images/map.png)

## Latest measurements

*There were **35** measurements in the last **1 hour**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-11-30 22:27:56 | Thalgahagoda (Nilwala Ganga) | 1.45 | 🟡 Alert | 0.000 |  |
| 2026-11-30 22:13:50 | Magura (Kalu Ganga) | 2.26 | 🟢 Normal | 0.175 | 🔺 Rising |
| 2026-11-30 22:13:10 | Dunamale (Aththanagalu Oya) | 2.20 | 🟢 Normal | 0.000 |  |
| 2026-11-30 22:06:53 | Kithulgala (Kelani Ganga) | 1.70 | 🟢 Normal | 0.021 | 🔺 Rising |
| 2026-11-30 22:06:48 | Pitabeddara (Nilwala Ganga) | 1.47 | 🟢 Normal | -0.010 |  |
| 2026-11-30 22:06:36 | Norwood (Kelani Ganga) | 0.80 | 🟢 Normal | 0.000 |  |
| 2026-11-30 22:06:33 | Peradeniya (Mahaweli Ganga) | 2.48 | 🟢 Normal | 0.048 | 🔺 Rising |
| 2026-11-30 22:05:59 | Urawa (Nilwala Ganga) | 1.02 | 🟢 Normal | 0.031 | 🔺 Rising |
| 2026-11-30 22:05:51 | Giriulla (Maha Oya) | 1.48 | 🟢 Normal | -0.010 |  |
| 2026-11-30 22:05:47 | Rathnapura (Kalu Ganga) | 1.97 | 🟢 Normal | -0.059 |  |
| 2026-11-30 22:05:28 | Putupaula (Kalu Ganga) | 1.07 | 🟢 Normal | -0.030 |  |
| 2026-11-30 22:05:27 | Baddegama (Gin Ganga) | 1.85 | 🟢 Normal | -0.010 |  |
| 2026-11-30 22:05:09 | Holombuwa (Kelani Ganga) | 0.74 | 🟢 Normal | 0.000 |  |
| 2026-11-30 22:05:07 | Thaldena (Mahaweli Ganga) | 0.44 | 🟢 Normal | -0.010 |  |
| 2026-11-30 22:04:47 | Thawalama (Gin Ganga) | 2.46 | 🟢 Normal | 0.040 | 🔺 Rising |
| 2026-11-30 22:04:14 | Deraniyagala (Kelani Ganga) | 0.63 | 🟢 Normal | -0.010 |  |
| 2026-11-30 22:04:06 | Moragaswewa (Deduru Oya) | 1.10 | 🟢 Normal | -0.005 |  |
| 2026-11-30 22:03:37 | Badalgama (Maha Oya) | 2.76 | 🟢 Normal | -0.010 |  |
| 2026-11-30 22:03:33 | Hanwella (Kelani Ganga) | 1.62 | 🟢 Normal | -0.033 |  |
| 2026-11-30 22:03:17 | Thanamalwila (Kirindi Oya) | 1.33 | 🟢 Normal | -0.010 |  |
| 2026-11-30 22:02:58 | Katharagama (Menik Ganga) | 0.56 | 🟢 Normal | 0.000 |  |
| 2026-11-30 22:02:40 | Yaka Wewa (Ma Oya) | 0.48 | 🟢 Normal | 0.000 |  |
| 2026-11-30 22:02:35 | Siyambalanduwa (Heda Oya) | 0.58 | 🟢 Normal | 0.000 |  |
| 2026-11-30 22:02:21 | Nagalagam Street (Kelani Ganga) | 0.46 | 🟢 Normal | -0.061 |  |
| 2026-11-30 22:02:20 | Nawalapitiya (Mahaweli Ganga) | 1.17 | 🟢 Normal | -0.010 |  |
| 2026-11-30 22:02:06 | Panadugama (Nilwala Ganga) | 5.16 | 🟡 Alert | -0.061 |  |
| 2026-11-30 22:02:05 | Moraketiya (Walawe Ganga) | 1.72 | 🟢 Normal | 0.000 |  |
| 2026-11-30 22:01:59 | Manampitiya (Mahaweli Ganga) | 1.15 | 🟢 Normal | 0.000 |  |
| 2026-11-30 22:01:35 | Kalawellawa (Millakanda) (Kalu Ganga) | 3.48 | 🟢 Normal | -0.021 |  |
| 2026-11-30 22:01:24 | Ellagawa (Kalu Ganga) | 5.65 | 🟢 Normal | -0.071 |  |
| 2026-11-30 22:01:22 | Glencourse (Kelani Ganga) | 9.96 | 🟢 Normal | 0.162 | 🔺 Rising |
| 2026-11-30 22:01:13 | Nakkala (Kumbukkan Oya) | 1.83 | 🟢 Normal | 0.985 | 🔺 Rising |
| 2026-11-30 22:01:09 | Kuda Oya (Kirindi Oya) | 1.69 | 🟢 Normal | 0.000 |  |
| 2026-11-30 22:00:48 | Horowpothana (Yan Oya) | 1.96 | 🟢 Normal | 0.000 |  |
| 2026-11-30 22:00:29 | Wellawaya (Kirindi Oya) | 1.24 | 🟢 Normal | 0.021 | 🔺 Rising |

## Latest by Station

*⌛ = Latest measurement is older than **24 hours**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-11-30 22:27:56 | Thalgahagoda (Nilwala Ganga) | 1.45 | 🟡 Alert | 0.000 |  |
| 2026-11-30 22:02:06 | Panadugama (Nilwala Ganga) | 5.16 | 🟡 Alert | -0.061 |  |
| 2026-11-30 22:01:13 | Nakkala (Kumbukkan Oya) | 1.83 | 🟢 Normal | 0.985 | 🔺 Rising |
| 2026-11-30 22:13:50 | Magura (Kalu Ganga) | 2.26 | 🟢 Normal | 0.175 | 🔺 Rising |
| 2026-11-30 22:01:22 | Glencourse (Kelani Ganga) | 9.96 | 🟢 Normal | 0.162 | 🔺 Rising |
| 2026-11-30 18:00:20 | Weraganthota (Mahaweli Ganga) | -2.35 | 🟢 Normal | 0.136 | 🔺 Rising |
| 2026-11-30 22:06:33 | Peradeniya (Mahaweli Ganga) | 2.48 | 🟢 Normal | 0.048 | 🔺 Rising |
| 2026-11-30 22:04:47 | Thawalama (Gin Ganga) | 2.46 | 🟢 Normal | 0.040 | 🔺 Rising |
| 2026-11-30 22:05:59 | Urawa (Nilwala Ganga) | 1.02 | 🟢 Normal | 0.031 | 🔺 Rising |
| 2026-11-30 22:00:29 | Wellawaya (Kirindi Oya) | 1.24 | 🟢 Normal | 0.021 | 🔺 Rising |
| 2026-11-30 22:06:53 | Kithulgala (Kelani Ganga) | 1.70 | 🟢 Normal | 0.021 | 🔺 Rising |
| 2026-11-30 22:02:40 | Yaka Wewa (Ma Oya) | 0.48 | 🟢 Normal | 0.000 |  |
| 2026-11-30 22:00:48 | Horowpothana (Yan Oya) | 1.96 | 🟢 Normal | 0.000 |  |
| 2026-11-30 18:06:15 | Galgamuwa (Mee Oya) | 0.17 | 🟢 Normal | 0.000 |  |
| 2026-11-30 22:06:36 | Norwood (Kelani Ganga) | 0.80 | 🟢 Normal | 0.000 |  |
| 2026-11-30 21:01:56 | Padiyathalawa (Maduru Oya) | 0.43 | 🟢 Normal | 0.000 |  |
| 2026-11-30 22:02:05 | Moraketiya (Walawe Ganga) | 1.72 | 🟢 Normal | 0.000 |  |
| 2026-11-30 22:02:35 | Siyambalanduwa (Heda Oya) | 0.58 | 🟢 Normal | 0.000 |  |
| 2026-11-30 22:13:10 | Dunamale (Aththanagalu Oya) | 2.20 | 🟢 Normal | 0.000 |  |
| 2026-11-30 22:02:58 | Katharagama (Menik Ganga) | 0.56 | 🟢 Normal | 0.000 |  |
| 2026-11-30 22:05:09 | Holombuwa (Kelani Ganga) | 0.74 | 🟢 Normal | 0.000 |  |
| 2026-11-30 22:01:59 | Manampitiya (Mahaweli Ganga) | 1.15 | 🟢 Normal | 0.000 |  |
| 2026-11-30 22:01:09 | Kuda Oya (Kirindi Oya) | 1.69 | 🟢 Normal | 0.000 |  |
| 2026-11-30 22:04:06 | Moragaswewa (Deduru Oya) | 1.10 | 🟢 Normal | -0.005 |  |
| 2026-11-30 22:04:14 | Deraniyagala (Kelani Ganga) | 0.63 | 🟢 Normal | -0.010 |  |
| 2026-11-30 22:03:37 | Badalgama (Maha Oya) | 2.76 | 🟢 Normal | -0.010 |  |
| 2026-11-30 22:02:20 | Nawalapitiya (Mahaweli Ganga) | 1.17 | 🟢 Normal | -0.010 |  |
| 2026-11-30 22:05:51 | Giriulla (Maha Oya) | 1.48 | 🟢 Normal | -0.010 |  |
| 2026-11-30 22:05:07 | Thaldena (Mahaweli Ganga) | 0.44 | 🟢 Normal | -0.010 |  |
| 2026-11-30 22:05:27 | Baddegama (Gin Ganga) | 1.85 | 🟢 Normal | -0.010 |  |
| 2026-11-30 22:06:48 | Pitabeddara (Nilwala Ganga) | 1.47 | 🟢 Normal | -0.010 |  |
| 2026-11-30 18:00:44 | Thanthirimale (Malwathu Oya) | 1.21 | 🟢 Normal | -0.010 |  |
| 2026-11-30 22:03:17 | Thanamalwila (Kirindi Oya) | 1.33 | 🟢 Normal | -0.010 |  |
| 2026-11-30 22:01:35 | Kalawellawa (Millakanda) (Kalu Ganga) | 3.48 | 🟢 Normal | -0.021 |  |
| 2026-11-30 22:05:28 | Putupaula (Kalu Ganga) | 1.07 | 🟢 Normal | -0.030 |  |
| 2026-11-30 22:03:33 | Hanwella (Kelani Ganga) | 1.62 | 🟢 Normal | -0.033 |  |
| 2026-11-30 22:05:47 | Rathnapura (Kalu Ganga) | 1.97 | 🟢 Normal | -0.059 |  |
| 2026-11-30 22:02:21 | Nagalagam Street (Kelani Ganga) | 0.46 | 🟢 Normal | -0.061 |  |
| 2026-11-30 22:01:24 | Ellagawa (Kalu Ganga) | 5.65 | 🟢 Normal | -0.071 |  |

## River Water Level Charts by Station

### Thalgahagoda (Nilwala Ganga)

![Thalgahagoda](images/stations/thalgahagoda.png)

### Panadugama (Nilwala Ganga)

![Panadugama](images/stations/panadugama.png)

### Nakkala (Kumbukkan Oya)

![Nakkala](images/stations/nakkala.png)

### Magura (Kalu Ganga)

![Magura](images/stations/magura.png)

### Glencourse (Kelani Ganga)

![Glencourse](images/stations/glencourse.png)

### Weraganthota (Mahaweli Ganga)

![Weraganthota](images/stations/weraganthota.png)

### Peradeniya (Mahaweli Ganga)

![Peradeniya](images/stations/peradeniya.png)

### Thawalama (Gin Ganga)

![Thawalama](images/stations/thawalama.png)

### Urawa (Nilwala Ganga)

![Urawa](images/stations/urawa.png)

### Wellawaya (Kirindi Oya)

![Wellawaya](images/stations/wellawaya.png)

### Kithulgala (Kelani Ganga)

![Kithulgala](images/stations/kithulgala.png)

### Yaka Wewa (Ma Oya)

![Yaka Wewa](images/stations/yaka-wewa.png)

### Horowpothana (Yan Oya)

![Horowpothana](images/stations/horowpothana.png)

### Galgamuwa (Mee Oya)

![Galgamuwa](images/stations/galgamuwa.png)

### Norwood (Kelani Ganga)

![Norwood](images/stations/norwood.png)

### Padiyathalawa (Maduru Oya)

![Padiyathalawa](images/stations/padiyathalawa.png)

### Moraketiya (Walawe Ganga)

![Moraketiya](images/stations/moraketiya.png)

### Siyambalanduwa (Heda Oya)

![Siyambalanduwa](images/stations/siyambalanduwa.png)

### Dunamale (Aththanagalu Oya)

![Dunamale](images/stations/dunamale.png)

### Katharagama (Menik Ganga)

![Katharagama](images/stations/katharagama.png)

### Holombuwa (Kelani Ganga)

![Holombuwa](images/stations/holombuwa.png)

### Manampitiya (Mahaweli Ganga)

![Manampitiya](images/stations/manampitiya.png)

### Kuda Oya (Kirindi Oya)

![Kuda Oya](images/stations/kuda-oya.png)

### Moragaswewa (Deduru Oya)

![Moragaswewa](images/stations/moragaswewa.png)

### Deraniyagala (Kelani Ganga)

![Deraniyagala](images/stations/deraniyagala.png)

### Badalgama (Maha Oya)

![Badalgama](images/stations/badalgama.png)

### Nawalapitiya (Mahaweli Ganga)

![Nawalapitiya](images/stations/nawalapitiya.png)

### Giriulla (Maha Oya)

![Giriulla](images/stations/giriulla.png)

### Thaldena (Mahaweli Ganga)

![Thaldena](images/stations/thaldena.png)

### Baddegama (Gin Ganga)

![Baddegama](images/stations/baddegama.png)

### Pitabeddara (Nilwala Ganga)

![Pitabeddara](images/stations/pitabeddara.png)

### Thanthirimale (Malwathu Oya)

![Thanthirimale](images/stations/thanthirimale.png)

### Thanamalwila (Kirindi Oya)

![Thanamalwila](images/stations/thanamalwila.png)

### Kalawellawa (Millakanda) (Kalu Ganga)

![Kalawellawa (Millakanda)](images/stations/kalawellawa-(millakanda).png)

### Putupaula (Kalu Ganga)

![Putupaula](images/stations/putupaula.png)

### Hanwella (Kelani Ganga)

![Hanwella](images/stations/hanwella.png)

### Rathnapura (Kalu Ganga)

![Rathnapura](images/stations/rathnapura.png)

### Nagalagam Street (Kelani Ganga)

![Nagalagam Street](images/stations/nagalagam-street.png)

### Ellagawa (Kalu Ganga)

![Ellagawa](images/stations/ellagawa.png)

![Maintainer](https://img.shields.io/badge/maintainer-nuuuwan-red)
![MadeWith](https://img.shields.io/badge/made_with-python-blue)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)