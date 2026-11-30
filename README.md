# lk_irrigation 🇱🇰

![Status: Live](https://img.shields.io/badge/status-live-brightgreen)
![LastUpdated](https://img.shields.io/badge/last_updated-2026--11--30_23:03:21-green)

Realtime Data about *River Water Levels* in Sri Lanka, from the [Irrigation Deptartment](https://www.irrigation.gov.lk)'s [Hydrology and Disaster Management](https://www.irrigation.gov.lk/web/index.php?option=com_content&view=article&id=27&Itemid=128&lang=en) Division.

- [Complete Dataset](data/rwlds) with **330,143 measurements** from **39** stations.
- [Scrape and load logic](src/lk_irrigation/rwld/RiverWaterLevelDataLoadMixin.py)
- [Original Data source](https://www.arcgis.com/apps/dashboards/2cffe83c9ff5497d97375498bdf3ff38)

🇱🇰 River water alerts: 🟡 Thalgahagoda — Alert; 🟡 Panadugama — Alert
Source: Sri Lanka Irrigation Department https://www.irrigation.gov.lk
Repo: https://github.com/nuuuwan/lk_irrigation
## River Water Level Map

![River Water Level Map](images/map.png)

## Latest measurements

*There were **18** measurements in the last **1 hour**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-11-30 23:03:21 | Moraketiya (Walawe Ganga) | 1.72 | 🟢 Normal | 0.000 |  |
| 2026-11-30 23:02:59 | Pitabeddara (Nilwala Ganga) | 1.46 | 🟢 Normal | -0.011 |  |
| 2026-11-30 23:02:56 | Moragaswewa (Deduru Oya) | 1.09 | 🟢 Normal | -0.010 |  |
| 2026-11-30 23:02:42 | Deraniyagala (Kelani Ganga) | 0.63 | 🟢 Normal | 0.000 |  |
| 2026-11-30 23:02:31 | Kithulgala (Kelani Ganga) | 1.70 | 🟢 Normal | 0.000 |  |
| 2026-11-30 23:02:16 | Dunamale (Aththanagalu Oya) | 2.18 | 🟢 Normal | -0.024 |  |
| 2026-11-30 23:02:15 | Siyambalanduwa (Heda Oya) | 0.58 | 🟢 Normal | 0.000 |  |
| 2026-11-30 23:02:14 | Nawalapitiya (Mahaweli Ganga) | 1.16 | 🟢 Normal | -0.010 |  |
| 2026-11-30 23:01:42 | Yaka Wewa (Ma Oya) | 0.48 | 🟢 Normal | 0.000 |  |
| 2026-11-30 23:01:41 | Kuda Oya (Kirindi Oya) | 1.69 | 🟢 Normal | 0.000 |  |
| 2026-11-30 23:01:18 | Ellagawa (Kalu Ganga) | 5.63 | 🟢 Normal | -0.020 |  |
| 2026-11-30 23:01:17 | Katharagama (Menik Ganga) | 0.56 | 🟢 Normal | 0.000 |  |
| 2026-11-30 23:01:12 | Nakkala (Kumbukkan Oya) | 0.83 | 🟢 Normal | -1.000 |  |
| 2026-11-30 23:01:07 | Manampitiya (Mahaweli Ganga) | 1.15 | 🟢 Normal | 0.000 |  |
| 2026-11-30 23:01:05 | Kalawellawa (Millakanda) (Kalu Ganga) | 3.46 | 🟢 Normal | -0.020 |  |
| 2026-11-30 23:00:56 | Horowpothana (Yan Oya) | 1.95 | 🟢 Normal | -0.010 |  |
| 2026-11-30 23:00:54 | Glencourse (Kelani Ganga) | 9.99 | 🟢 Normal | 0.030 | 🔺 Rising |
| 2026-11-30 23:00:16 | Wellawaya (Kirindi Oya) | 1.25 | 🟢 Normal | 0.010 | 🔺 Rising |

## Latest by Station

*⌛ = Latest measurement is older than **24 hours**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-11-30 22:27:56 | Thalgahagoda (Nilwala Ganga) | 1.45 | 🟡 Alert | 0.000 |  |
| 2026-11-30 22:02:06 | Panadugama (Nilwala Ganga) | 5.16 | 🟡 Alert | -0.061 |  |
| 2026-11-30 22:13:50 | Magura (Kalu Ganga) | 2.26 | 🟢 Normal | 0.175 | 🔺 Rising |
| 2026-11-30 18:00:20 | Weraganthota (Mahaweli Ganga) | -2.35 | 🟢 Normal | 0.136 | 🔺 Rising |
| 2026-11-30 22:06:33 | Peradeniya (Mahaweli Ganga) | 2.48 | 🟢 Normal | 0.048 | 🔺 Rising |
| 2026-11-30 22:04:47 | Thawalama (Gin Ganga) | 2.46 | 🟢 Normal | 0.040 | 🔺 Rising |
| 2026-11-30 22:05:59 | Urawa (Nilwala Ganga) | 1.02 | 🟢 Normal | 0.031 | 🔺 Rising |
| 2026-11-30 23:00:54 | Glencourse (Kelani Ganga) | 9.99 | 🟢 Normal | 0.030 | 🔺 Rising |
| 2026-11-30 23:00:16 | Wellawaya (Kirindi Oya) | 1.25 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-11-30 23:02:31 | Kithulgala (Kelani Ganga) | 1.70 | 🟢 Normal | 0.000 |  |
| 2026-11-30 23:01:42 | Yaka Wewa (Ma Oya) | 0.48 | 🟢 Normal | 0.000 |  |
| 2026-11-30 18:06:15 | Galgamuwa (Mee Oya) | 0.17 | 🟢 Normal | 0.000 |  |
| 2026-11-30 22:06:36 | Norwood (Kelani Ganga) | 0.80 | 🟢 Normal | 0.000 |  |
| 2026-11-30 23:02:42 | Deraniyagala (Kelani Ganga) | 0.63 | 🟢 Normal | 0.000 |  |
| 2026-11-30 21:01:56 | Padiyathalawa (Maduru Oya) | 0.43 | 🟢 Normal | 0.000 |  |
| 2026-11-30 23:03:21 | Moraketiya (Walawe Ganga) | 1.72 | 🟢 Normal | 0.000 |  |
| 2026-11-30 23:02:15 | Siyambalanduwa (Heda Oya) | 0.58 | 🟢 Normal | 0.000 |  |
| 2026-11-30 23:01:17 | Katharagama (Menik Ganga) | 0.56 | 🟢 Normal | 0.000 |  |
| 2026-11-30 22:05:09 | Holombuwa (Kelani Ganga) | 0.74 | 🟢 Normal | 0.000 |  |
| 2026-11-30 23:01:07 | Manampitiya (Mahaweli Ganga) | 1.15 | 🟢 Normal | 0.000 |  |
| 2026-11-30 23:01:41 | Kuda Oya (Kirindi Oya) | 1.69 | 🟢 Normal | 0.000 |  |
| 2026-11-30 22:03:37 | Badalgama (Maha Oya) | 2.76 | 🟢 Normal | -0.010 |  |
| 2026-11-30 22:05:51 | Giriulla (Maha Oya) | 1.48 | 🟢 Normal | -0.010 |  |
| 2026-11-30 23:00:56 | Horowpothana (Yan Oya) | 1.95 | 🟢 Normal | -0.010 |  |
| 2026-11-30 23:02:14 | Nawalapitiya (Mahaweli Ganga) | 1.16 | 🟢 Normal | -0.010 |  |
| 2026-11-30 22:05:07 | Thaldena (Mahaweli Ganga) | 0.44 | 🟢 Normal | -0.010 |  |
| 2026-11-30 23:02:56 | Moragaswewa (Deduru Oya) | 1.09 | 🟢 Normal | -0.010 |  |
| 2026-11-30 22:05:27 | Baddegama (Gin Ganga) | 1.85 | 🟢 Normal | -0.010 |  |
| 2026-11-30 18:00:44 | Thanthirimale (Malwathu Oya) | 1.21 | 🟢 Normal | -0.010 |  |
| 2026-11-30 22:03:17 | Thanamalwila (Kirindi Oya) | 1.33 | 🟢 Normal | -0.010 |  |
| 2026-11-30 23:02:59 | Pitabeddara (Nilwala Ganga) | 1.46 | 🟢 Normal | -0.011 |  |
| 2026-11-30 23:01:18 | Ellagawa (Kalu Ganga) | 5.63 | 🟢 Normal | -0.020 |  |
| 2026-11-30 23:01:05 | Kalawellawa (Millakanda) (Kalu Ganga) | 3.46 | 🟢 Normal | -0.020 |  |
| 2026-11-30 23:02:16 | Dunamale (Aththanagalu Oya) | 2.18 | 🟢 Normal | -0.024 |  |
| 2026-11-30 22:05:28 | Putupaula (Kalu Ganga) | 1.07 | 🟢 Normal | -0.030 |  |
| 2026-11-30 22:03:33 | Hanwella (Kelani Ganga) | 1.62 | 🟢 Normal | -0.033 |  |
| 2026-11-30 22:05:47 | Rathnapura (Kalu Ganga) | 1.97 | 🟢 Normal | -0.059 |  |
| 2026-11-30 22:02:21 | Nagalagam Street (Kelani Ganga) | 0.46 | 🟢 Normal | -0.061 |  |
| 2026-11-30 23:01:12 | Nakkala (Kumbukkan Oya) | 0.83 | 🟢 Normal | -1.000 |  |

## River Water Level Charts by Station

### Thalgahagoda (Nilwala Ganga)

![Thalgahagoda](images/stations/thalgahagoda.png)

### Panadugama (Nilwala Ganga)

![Panadugama](images/stations/panadugama.png)

### Magura (Kalu Ganga)

![Magura](images/stations/magura.png)

### Weraganthota (Mahaweli Ganga)

![Weraganthota](images/stations/weraganthota.png)

### Peradeniya (Mahaweli Ganga)

![Peradeniya](images/stations/peradeniya.png)

### Thawalama (Gin Ganga)

![Thawalama](images/stations/thawalama.png)

### Urawa (Nilwala Ganga)

![Urawa](images/stations/urawa.png)

### Glencourse (Kelani Ganga)

![Glencourse](images/stations/glencourse.png)

### Wellawaya (Kirindi Oya)

![Wellawaya](images/stations/wellawaya.png)

### Kithulgala (Kelani Ganga)

![Kithulgala](images/stations/kithulgala.png)

### Yaka Wewa (Ma Oya)

![Yaka Wewa](images/stations/yaka-wewa.png)

### Galgamuwa (Mee Oya)

![Galgamuwa](images/stations/galgamuwa.png)

### Norwood (Kelani Ganga)

![Norwood](images/stations/norwood.png)

### Deraniyagala (Kelani Ganga)

![Deraniyagala](images/stations/deraniyagala.png)

### Padiyathalawa (Maduru Oya)

![Padiyathalawa](images/stations/padiyathalawa.png)

### Moraketiya (Walawe Ganga)

![Moraketiya](images/stations/moraketiya.png)

### Siyambalanduwa (Heda Oya)

![Siyambalanduwa](images/stations/siyambalanduwa.png)

### Katharagama (Menik Ganga)

![Katharagama](images/stations/katharagama.png)

### Holombuwa (Kelani Ganga)

![Holombuwa](images/stations/holombuwa.png)

### Manampitiya (Mahaweli Ganga)

![Manampitiya](images/stations/manampitiya.png)

### Kuda Oya (Kirindi Oya)

![Kuda Oya](images/stations/kuda-oya.png)

### Badalgama (Maha Oya)

![Badalgama](images/stations/badalgama.png)

### Giriulla (Maha Oya)

![Giriulla](images/stations/giriulla.png)

### Horowpothana (Yan Oya)

![Horowpothana](images/stations/horowpothana.png)

### Nawalapitiya (Mahaweli Ganga)

![Nawalapitiya](images/stations/nawalapitiya.png)

### Thaldena (Mahaweli Ganga)

![Thaldena](images/stations/thaldena.png)

### Moragaswewa (Deduru Oya)

![Moragaswewa](images/stations/moragaswewa.png)

### Baddegama (Gin Ganga)

![Baddegama](images/stations/baddegama.png)

### Thanthirimale (Malwathu Oya)

![Thanthirimale](images/stations/thanthirimale.png)

### Thanamalwila (Kirindi Oya)

![Thanamalwila](images/stations/thanamalwila.png)

### Pitabeddara (Nilwala Ganga)

![Pitabeddara](images/stations/pitabeddara.png)

### Ellagawa (Kalu Ganga)

![Ellagawa](images/stations/ellagawa.png)

### Kalawellawa (Millakanda) (Kalu Ganga)

![Kalawellawa (Millakanda)](images/stations/kalawellawa-(millakanda).png)

### Dunamale (Aththanagalu Oya)

![Dunamale](images/stations/dunamale.png)

### Putupaula (Kalu Ganga)

![Putupaula](images/stations/putupaula.png)

### Hanwella (Kelani Ganga)

![Hanwella](images/stations/hanwella.png)

### Rathnapura (Kalu Ganga)

![Rathnapura](images/stations/rathnapura.png)

### Nagalagam Street (Kelani Ganga)

![Nagalagam Street](images/stations/nagalagam-street.png)

### Nakkala (Kumbukkan Oya)

![Nakkala](images/stations/nakkala.png)

![Maintainer](https://img.shields.io/badge/maintainer-nuuuwan-red)
![MadeWith](https://img.shields.io/badge/made_with-python-blue)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)