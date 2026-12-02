# lk_irrigation 🇱🇰

![Status: Live](https://img.shields.io/badge/status-live-brightgreen)
![LastUpdated](https://img.shields.io/badge/last_updated-2026--12--03_01:23:11-green)

Realtime Data about *River Water Levels* in Sri Lanka, from the [Irrigation Deptartment](https://www.irrigation.gov.lk)'s [Hydrology and Disaster Management](https://www.irrigation.gov.lk/web/index.php?option=com_content&view=article&id=27&Itemid=128&lang=en) Division.

- [Complete Dataset](data/rwlds) with **332,008 measurements** from **39** stations.
- [Scrape and load logic](src/lk_irrigation/rwld/RiverWaterLevelDataLoadMixin.py)
- [Original Data source](https://www.arcgis.com/apps/dashboards/2cffe83c9ff5497d97375498bdf3ff38)

🇱🇰 River water alerts: 🟡 Dunamale — Alert; 🟡 Panadugama — Alert; 🟡 Magura — Alert
Source: Sri Lanka Irrigation Department https://www.irrigation.gov.lk
Repo: https://github.com/nuuuwan/lk_irrigation
## River Water Level Map

![River Water Level Map](images/map.png)

## Latest measurements

*There were **26** measurements in the last **1 hour**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-03 01:23:11 | Panadugama (Nilwala Ganga) | 5.40 | 🟡 Alert | 0.015 | 🔺 Rising |
| 2026-12-03 01:18:28 | Thanamalwila (Kirindi Oya) | 1.22 | 🟢 Normal | 0.000 |  |
| 2026-12-03 01:05:37 | Kithulgala (Kelani Ganga) | 1.84 | 🟢 Normal | 0.000 |  |
| 2026-12-03 01:04:27 | Katharagama (Menik Ganga) | 0.32 | 🟢 Normal | 0.000 |  |
| 2026-12-03 01:04:26 | Giriulla (Maha Oya) | 2.50 | 🟢 Normal | 0.255 | 🔺 Rising |
| 2026-12-03 01:04:25 | Urawa (Nilwala Ganga) | 1.68 | 🟢 Normal | 7.087 | 🔺 Rising |
| 2026-12-03 01:04:05 | Badalgama (Maha Oya) | 2.90 | 🟢 Normal | 0.095 | 🔺 Rising |
| 2026-12-03 01:03:50 | Holombuwa (Kelani Ganga) | 1.20 | 🟢 Normal | -0.118 |  |
| 2026-12-03 01:03:49 | Siyambalanduwa (Heda Oya) | 0.73 | 🟢 Normal | -0.009 |  |
| 2026-12-03 01:03:42 | Dunamale (Aththanagalu Oya) | 3.40 | 🟡 Alert | 0.050 | 🔺 Rising |
| 2026-12-03 01:03:12 | Yaka Wewa (Ma Oya) | 3.05 | 🟢 Normal | 0.102 | 🔺 Rising |
| 2026-12-03 01:02:54 | Kuda Oya (Kirindi Oya) | 1.58 | 🟢 Normal | 0.000 |  |
| 2026-12-03 01:02:35 | Baddegama (Gin Ganga) | 2.57 | 🟢 Normal | 0.059 | 🔺 Rising |
| 2026-12-03 01:02:28 | Peradeniya (Mahaweli Ganga) | 3.22 | 🟢 Normal | 0.119 | 🔺 Rising |
| 2026-12-03 01:02:26 | Hanwella (Kelani Ganga) | 3.46 | 🟢 Normal | 0.212 | 🔺 Rising |
| 2026-12-03 01:02:20 | Deraniyagala (Kelani Ganga) | 0.81 | 🟢 Normal | -0.020 |  |
| 2026-12-03 01:01:53 | Rathnapura (Kalu Ganga) | 2.80 | 🟢 Normal | -0.105 |  |
| 2026-12-03 01:01:36 | Moragaswewa (Deduru Oya) | 0.41 | 🟢 Normal | -0.005 |  |
| 2026-12-03 01:01:20 | Padiyathalawa (Maduru Oya) | 1.20 | 🟢 Normal | 0.089 | 🔺 Rising |
| 2026-12-03 01:01:18 | Nawalapitiya (Mahaweli Ganga) | 1.35 | 🟢 Normal | -0.131 |  |
| 2026-12-03 01:01:01 | Moraketiya (Walawe Ganga) | 2.40 | 🟢 Normal | 0.020 | 🔺 Rising |
| 2026-12-03 01:01:00 | Ellagawa (Kalu Ganga) | 5.98 | 🟢 Normal | 0.020 | 🔺 Rising |
| 2026-12-03 01:00:55 | Nakkala (Kumbukkan Oya) | 1.00 | 🟢 Normal | -0.030 |  |
| 2026-12-03 01:00:34 | Thawalama (Gin Ganga) | 2.73 | 🟢 Normal | 0.033 | 🔺 Rising |
| 2026-12-03 01:00:27 | Wellawaya (Kirindi Oya) | 1.56 | 🟢 Normal | -0.030 |  |
| 2026-12-03 01:00:11 | Urawa (Nilwala Ganga) | 1.18 | 🟢 Normal | 7.087 | 🔺 Rising |

## Latest by Station

*⌛ = Latest measurement is older than **24 hours**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-03 01:03:42 | Dunamale (Aththanagalu Oya) | 3.40 | 🟡 Alert | 0.050 | 🔺 Rising |
| 2026-12-03 01:23:11 | Panadugama (Nilwala Ganga) | 5.40 | 🟡 Alert | 0.015 | 🔺 Rising |
| 2026-12-03 00:16:57 | Magura (Kalu Ganga) | 4.58 | 🟡 Alert | -72.000 |  |
| 2026-12-03 01:04:25 | Urawa (Nilwala Ganga) | 1.68 | 🟢 Normal | 7.087 | 🔺 Rising |
| 2026-12-03 01:04:26 | Giriulla (Maha Oya) | 2.50 | 🟢 Normal | 0.255 | 🔺 Rising |
| 2026-12-03 01:02:26 | Hanwella (Kelani Ganga) | 3.46 | 🟢 Normal | 0.212 | 🔺 Rising |
| 2026-12-03 01:02:28 | Peradeniya (Mahaweli Ganga) | 3.22 | 🟢 Normal | 0.119 | 🔺 Rising |
| 2026-12-03 01:03:12 | Yaka Wewa (Ma Oya) | 3.05 | 🟢 Normal | 0.102 | 🔺 Rising |
| 2026-12-03 00:12:08 | Putupaula (Kalu Ganga) | 1.05 | 🟢 Normal | 0.097 | 🔺 Rising |
| 2026-12-03 01:04:05 | Badalgama (Maha Oya) | 2.90 | 🟢 Normal | 0.095 | 🔺 Rising |
| 2026-12-03 01:01:20 | Padiyathalawa (Maduru Oya) | 1.20 | 🟢 Normal | 0.089 | 🔺 Rising |
| 2026-12-03 01:02:35 | Baddegama (Gin Ganga) | 2.57 | 🟢 Normal | 0.059 | 🔺 Rising |
| 2026-12-02 18:02:44 | Weraganthota (Mahaweli Ganga) | -1.90 | 🟢 Normal | 0.049 | 🔺 Rising |
| 2026-12-03 01:00:34 | Thawalama (Gin Ganga) | 2.73 | 🟢 Normal | 0.033 | 🔺 Rising |
| 2026-12-03 00:03:04 | Manampitiya (Mahaweli Ganga) | 1.88 | 🟢 Normal | 0.031 | 🔺 Rising |
| 2026-12-03 00:03:18 | Thaldena (Mahaweli Ganga) | 0.56 | 🟢 Normal | 0.024 | 🔺 Rising |
| 2026-12-03 01:01:00 | Ellagawa (Kalu Ganga) | 5.98 | 🟢 Normal | 0.020 | 🔺 Rising |
| 2026-12-03 01:01:01 | Moraketiya (Walawe Ganga) | 2.40 | 🟢 Normal | 0.020 | 🔺 Rising |
| 2026-12-03 00:00:17 | Horowpothana (Yan Oya) | 4.88 | 🟢 Normal | 0.011 | 🔺 Rising |
| 2026-12-03 00:00:59 | Thalgahagoda (Nilwala Ganga) | 1.16 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-03 01:05:37 | Kithulgala (Kelani Ganga) | 1.84 | 🟢 Normal | 0.000 |  |
| 2026-12-02 18:09:41 | Galgamuwa (Mee Oya) | 0.29 | 🟢 Normal | 0.000 |  |
| 2026-12-03 01:04:27 | Katharagama (Menik Ganga) | 0.32 | 🟢 Normal | 0.000 |  |
| 2026-12-03 01:02:54 | Kuda Oya (Kirindi Oya) | 1.58 | 🟢 Normal | 0.000 |  |
| 2026-12-03 01:18:28 | Thanamalwila (Kirindi Oya) | 1.22 | 🟢 Normal | 0.000 |  |
| 2026-12-03 01:01:36 | Moragaswewa (Deduru Oya) | 0.41 | 🟢 Normal | -0.005 |  |
| 2026-12-03 01:03:49 | Siyambalanduwa (Heda Oya) | 0.73 | 🟢 Normal | -0.009 |  |
| 2026-12-03 00:02:45 | Norwood (Kelani Ganga) | 1.01 | 🟢 Normal | -0.011 |  |
| 2026-12-03 00:14:54 | Kalawellawa (Millakanda) (Kalu Ganga) | 2.94 | 🟢 Normal | -0.019 |  |
| 2026-12-03 01:02:20 | Deraniyagala (Kelani Ganga) | 0.81 | 🟢 Normal | -0.020 |  |
| 2026-12-03 00:12:58 | Nagalagam Street (Kelani Ganga) | 0.67 | 🟢 Normal | -0.028 |  |
| 2026-12-03 00:03:31 | Glencourse (Kelani Ganga) | 12.07 | 🟢 Normal | -0.029 |  |
| 2026-12-03 01:00:55 | Nakkala (Kumbukkan Oya) | 1.00 | 🟢 Normal | -0.030 |  |
| 2026-12-03 01:00:27 | Wellawaya (Kirindi Oya) | 1.56 | 🟢 Normal | -0.030 |  |
| 2026-12-02 18:09:59 | Thanthirimale (Malwathu Oya) | 1.50 | 🟢 Normal | -0.035 |  |
| 2026-12-03 01:01:53 | Rathnapura (Kalu Ganga) | 2.80 | 🟢 Normal | -0.105 |  |
| 2026-12-03 01:03:50 | Holombuwa (Kelani Ganga) | 1.20 | 🟢 Normal | -0.118 |  |
| 2026-12-03 01:01:18 | Nawalapitiya (Mahaweli Ganga) | 1.35 | 🟢 Normal | -0.131 |  |
| 2026-12-03 00:07:31 | Pitabeddara (Nilwala Ganga) | 2.95 | 🟢 Normal | -54.000 |  |

## River Water Level Charts by Station

### Dunamale (Aththanagalu Oya)

![Dunamale](images/stations/dunamale.png)

### Panadugama (Nilwala Ganga)

![Panadugama](images/stations/panadugama.png)

### Magura (Kalu Ganga)

![Magura](images/stations/magura.png)

### Urawa (Nilwala Ganga)

![Urawa](images/stations/urawa.png)

### Giriulla (Maha Oya)

![Giriulla](images/stations/giriulla.png)

### Hanwella (Kelani Ganga)

![Hanwella](images/stations/hanwella.png)

### Peradeniya (Mahaweli Ganga)

![Peradeniya](images/stations/peradeniya.png)

### Yaka Wewa (Ma Oya)

![Yaka Wewa](images/stations/yaka-wewa.png)

### Putupaula (Kalu Ganga)

![Putupaula](images/stations/putupaula.png)

### Badalgama (Maha Oya)

![Badalgama](images/stations/badalgama.png)

### Padiyathalawa (Maduru Oya)

![Padiyathalawa](images/stations/padiyathalawa.png)

### Baddegama (Gin Ganga)

![Baddegama](images/stations/baddegama.png)

### Weraganthota (Mahaweli Ganga)

![Weraganthota](images/stations/weraganthota.png)

### Thawalama (Gin Ganga)

![Thawalama](images/stations/thawalama.png)

### Manampitiya (Mahaweli Ganga)

![Manampitiya](images/stations/manampitiya.png)

### Thaldena (Mahaweli Ganga)

![Thaldena](images/stations/thaldena.png)

### Ellagawa (Kalu Ganga)

![Ellagawa](images/stations/ellagawa.png)

### Moraketiya (Walawe Ganga)

![Moraketiya](images/stations/moraketiya.png)

### Horowpothana (Yan Oya)

![Horowpothana](images/stations/horowpothana.png)

### Thalgahagoda (Nilwala Ganga)

![Thalgahagoda](images/stations/thalgahagoda.png)

### Kithulgala (Kelani Ganga)

![Kithulgala](images/stations/kithulgala.png)

### Galgamuwa (Mee Oya)

![Galgamuwa](images/stations/galgamuwa.png)

### Katharagama (Menik Ganga)

![Katharagama](images/stations/katharagama.png)

### Kuda Oya (Kirindi Oya)

![Kuda Oya](images/stations/kuda-oya.png)

### Thanamalwila (Kirindi Oya)

![Thanamalwila](images/stations/thanamalwila.png)

### Moragaswewa (Deduru Oya)

![Moragaswewa](images/stations/moragaswewa.png)

### Siyambalanduwa (Heda Oya)

![Siyambalanduwa](images/stations/siyambalanduwa.png)

### Norwood (Kelani Ganga)

![Norwood](images/stations/norwood.png)

### Kalawellawa (Millakanda) (Kalu Ganga)

![Kalawellawa (Millakanda)](images/stations/kalawellawa-(millakanda).png)

### Deraniyagala (Kelani Ganga)

![Deraniyagala](images/stations/deraniyagala.png)

### Nagalagam Street (Kelani Ganga)

![Nagalagam Street](images/stations/nagalagam-street.png)

### Glencourse (Kelani Ganga)

![Glencourse](images/stations/glencourse.png)

### Nakkala (Kumbukkan Oya)

![Nakkala](images/stations/nakkala.png)

### Wellawaya (Kirindi Oya)

![Wellawaya](images/stations/wellawaya.png)

### Thanthirimale (Malwathu Oya)

![Thanthirimale](images/stations/thanthirimale.png)

### Rathnapura (Kalu Ganga)

![Rathnapura](images/stations/rathnapura.png)

### Holombuwa (Kelani Ganga)

![Holombuwa](images/stations/holombuwa.png)

### Nawalapitiya (Mahaweli Ganga)

![Nawalapitiya](images/stations/nawalapitiya.png)

### Pitabeddara (Nilwala Ganga)

![Pitabeddara](images/stations/pitabeddara.png)

![Maintainer](https://img.shields.io/badge/maintainer-nuuuwan-red)
![MadeWith](https://img.shields.io/badge/made_with-python-blue)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)