# lk_irrigation 🇱🇰

![Status: Live](https://img.shields.io/badge/status-live-brightgreen)
![LastUpdated](https://img.shields.io/badge/last_updated-2026--12--07_01:03:27-green)

Realtime Data about *River Water Levels* in Sri Lanka, from the [Irrigation Deptartment](https://www.irrigation.gov.lk)'s [Hydrology and Disaster Management](https://www.irrigation.gov.lk/web/index.php?option=com_content&view=article&id=27&Itemid=128&lang=en) Division.

- [Complete Dataset](data/rwlds) with **335,588 measurements** from **39** stations.
- [Scrape and load logic](src/lk_irrigation/rwld/RiverWaterLevelDataLoadMixin.py)
- [Original Data source](https://www.arcgis.com/apps/dashboards/2cffe83c9ff5497d97375498bdf3ff38)

🇱🇰 River water alerts: 🟠 Manampitiya — Minor Flood; 🟠 Panadugama — Minor Flood; 🟡 Thalgahagoda — Alert; 🟡 Horowpothana — Alert
Source: Sri Lanka Irrigation Department https://www.irrigation.gov.lk
Repo: https://github.com/nuuuwan/lk_irrigation
## River Water Level Map

![River Water Level Map](images/map.png)

## Latest measurements

*There were **16** measurements in the last **1 hour**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-07 01:03:27 | Kithulgala (Kelani Ganga) | 1.83 | 🟢 Normal | -0.020 |  |
| 2026-12-07 01:03:19 | Putupaula (Kalu Ganga) | 0.81 | 🟢 Normal | 0.023 | 🔺 Rising |
| 2026-12-07 01:02:44 | Deraniyagala (Kelani Ganga) | 0.87 | 🟢 Normal | -0.103 |  |
| 2026-12-07 01:02:30 | Thaldena (Mahaweli Ganga) | 1.53 | 🟢 Normal | -0.020 |  |
| 2026-12-07 01:02:27 | Thanamalwila (Kirindi Oya) | 1.17 | 🟢 Normal | 0.022 | 🔺 Rising |
| 2026-12-07 01:02:24 | Dunamale (Aththanagalu Oya) | 2.02 | 🟢 Normal | 0.000 |  |
| 2026-12-07 01:02:12 | Moragaswewa (Deduru Oya) | 4.29 | 🟢 Normal | 0.029 | 🔺 Rising |
| 2026-12-07 01:02:03 | Padiyathalawa (Maduru Oya) | 2.60 | 🟢 Normal | 0.000 |  |
| 2026-12-07 01:01:46 | Giriulla (Maha Oya) | 3.53 | 🟢 Normal | -0.021 |  |
| 2026-12-07 01:01:39 | Wellawaya (Kirindi Oya) | 1.16 | 🟢 Normal | 0.000 |  |
| 2026-12-07 01:01:28 | Kuda Oya (Kirindi Oya) | 1.64 | 🟢 Normal | -0.020 |  |
| 2026-12-07 01:01:28 | Glencourse (Kelani Ganga) | 11.10 | 🟢 Normal | 0.050 | 🔺 Rising |
| 2026-12-07 01:00:45 | Peradeniya (Mahaweli Ganga) | 3.67 | 🟢 Normal | -0.079 |  |
| 2026-12-07 01:00:45 | Nawalapitiya (Mahaweli Ganga) | 1.45 | 🟢 Normal | -0.030 |  |
| 2026-12-07 01:00:15 | Thalgahagoda (Nilwala Ganga) | 1.58 | 🟡 Alert | 0.024 | 🔺 Rising |
| 2026-12-07 01:00:12 | Horowpothana (Yan Oya) | 6.07 | 🟡 Alert | 0.011 | 🔺 Rising |

## Latest by Station

*⌛ = Latest measurement is older than **24 hours**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-07 00:02:00 | Manampitiya (Mahaweli Ganga) | 4.41 | 🟠 Minor Flood | 0.060 | 🔺 Rising |
| 2026-12-07 00:04:12 | Panadugama (Nilwala Ganga) | 6.07 | 🟠 Minor Flood | 0.057 | 🔺 Rising |
| 2026-12-07 01:00:15 | Thalgahagoda (Nilwala Ganga) | 1.58 | 🟡 Alert | 0.024 | 🔺 Rising |
| 2026-12-07 01:00:12 | Horowpothana (Yan Oya) | 6.07 | 🟡 Alert | 0.011 | 🔺 Rising |
| 2026-12-06 18:02:00 | Weraganthota (Mahaweli Ganga) | 1.65 | 🟢 Normal | 0.921 | 🔺 Rising |
| 2026-12-07 00:09:42 | Hanwella (Kelani Ganga) | 2.04 | 🟢 Normal | 0.200 | 🔺 Rising |
| 2026-12-07 00:02:20 | Nakkala (Kumbukkan Oya) | 2.16 | 🟢 Normal | 0.145 | 🔺 Rising |
| 2026-12-07 00:05:19 | Thawalama (Gin Ganga) | 3.05 | 🟢 Normal | 0.105 | 🔺 Rising |
| 2026-12-07 00:11:50 | Ellagawa (Kalu Ganga) | 5.87 | 🟢 Normal | 0.080 | 🔺 Rising |
| 2026-12-07 00:02:13 | Siyambalanduwa (Heda Oya) | 3.00 | 🟢 Normal | 0.080 | 🔺 Rising |
| 2026-12-07 01:01:28 | Glencourse (Kelani Ganga) | 11.10 | 🟢 Normal | 0.050 | 🔺 Rising |
| 2026-12-07 00:03:23 | Moraketiya (Walawe Ganga) | 2.45 | 🟢 Normal | 0.050 | 🔺 Rising |
| 2026-12-07 00:05:15 | Baddegama (Gin Ganga) | 2.54 | 🟢 Normal | 0.043 | 🔺 Rising |
| 2026-12-07 00:06:49 | Magura (Kalu Ganga) | 2.26 | 🟢 Normal | 0.038 | 🔺 Rising |
| 2026-12-07 01:02:12 | Moragaswewa (Deduru Oya) | 4.29 | 🟢 Normal | 0.029 | 🔺 Rising |
| 2026-12-07 00:12:43 | Nagalagam Street (Kelani Ganga) | 0.79 | 🟢 Normal | 0.027 | 🔺 Rising |
| 2026-12-07 01:03:19 | Putupaula (Kalu Ganga) | 0.81 | 🟢 Normal | 0.023 | 🔺 Rising |
| 2026-12-07 01:02:27 | Thanamalwila (Kirindi Oya) | 1.17 | 🟢 Normal | 0.022 | 🔺 Rising |
| 2026-12-07 00:08:11 | Katharagama (Menik Ganga) | 0.05 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-07 01:01:39 | Wellawaya (Kirindi Oya) | 1.16 | 🟢 Normal | 0.000 |  |
| 2026-12-07 00:01:34 | Yaka Wewa (Ma Oya) | 0.78 | 🟢 Normal | 0.000 |  |
| 2026-12-07 00:09:45 | Pitabeddara (Nilwala Ganga) | 3.75 | 🟢 Normal | 0.000 |  |
| 2026-12-07 00:14:16 | Norwood (Kelani Ganga) | 0.96 | 🟢 Normal | 0.000 |  |
| 2026-12-07 01:02:03 | Padiyathalawa (Maduru Oya) | 2.60 | 🟢 Normal | 0.000 |  |
| 2026-12-07 01:02:24 | Dunamale (Aththanagalu Oya) | 2.02 | 🟢 Normal | 0.000 |  |
| 2026-12-07 00:04:44 | Badalgama (Maha Oya) | 3.03 | 🟢 Normal | 0.000 |  |
| 2026-12-07 00:05:52 | Holombuwa (Kelani Ganga) | 1.16 | 🟢 Normal | 0.000 |  |
| 2026-12-06 18:14:00 | Thanthirimale (Malwathu Oya) | 2.08 | 🟢 Normal | 0.000 |  |
| 2026-12-07 00:17:22 | Kalawellawa (Millakanda) (Kalu Ganga) | 3.22 | 🟢 Normal | -0.017 |  |
| 2026-12-06 17:08:27 | Galgamuwa (Mee Oya) | 0.73 | 🟢 Normal | -0.018 |  |
| 2026-12-07 01:03:27 | Kithulgala (Kelani Ganga) | 1.83 | 🟢 Normal | -0.020 |  |
| 2026-12-07 01:02:30 | Thaldena (Mahaweli Ganga) | 1.53 | 🟢 Normal | -0.020 |  |
| 2026-12-07 01:01:28 | Kuda Oya (Kirindi Oya) | 1.64 | 🟢 Normal | -0.020 |  |
| 2026-12-07 01:01:46 | Giriulla (Maha Oya) | 3.53 | 🟢 Normal | -0.021 |  |
| 2026-12-07 01:00:45 | Nawalapitiya (Mahaweli Ganga) | 1.45 | 🟢 Normal | -0.030 |  |
| 2026-12-07 00:04:28 | Rathnapura (Kalu Ganga) | 2.42 | 🟢 Normal | -0.051 |  |
| 2026-12-07 01:00:45 | Peradeniya (Mahaweli Ganga) | 3.67 | 🟢 Normal | -0.079 |  |
| 2026-12-07 01:02:44 | Deraniyagala (Kelani Ganga) | 0.87 | 🟢 Normal | -0.103 |  |
| 2026-12-07 00:12:51 | Urawa (Nilwala Ganga) | 2.10 | 🟢 Normal | -15.652 |  |

## River Water Level Charts by Station

### Manampitiya (Mahaweli Ganga)

![Manampitiya](images/stations/manampitiya.png)

### Panadugama (Nilwala Ganga)

![Panadugama](images/stations/panadugama.png)

### Thalgahagoda (Nilwala Ganga)

![Thalgahagoda](images/stations/thalgahagoda.png)

### Horowpothana (Yan Oya)

![Horowpothana](images/stations/horowpothana.png)

### Weraganthota (Mahaweli Ganga)

![Weraganthota](images/stations/weraganthota.png)

### Hanwella (Kelani Ganga)

![Hanwella](images/stations/hanwella.png)

### Nakkala (Kumbukkan Oya)

![Nakkala](images/stations/nakkala.png)

### Thawalama (Gin Ganga)

![Thawalama](images/stations/thawalama.png)

### Ellagawa (Kalu Ganga)

![Ellagawa](images/stations/ellagawa.png)

### Siyambalanduwa (Heda Oya)

![Siyambalanduwa](images/stations/siyambalanduwa.png)

### Glencourse (Kelani Ganga)

![Glencourse](images/stations/glencourse.png)

### Moraketiya (Walawe Ganga)

![Moraketiya](images/stations/moraketiya.png)

### Baddegama (Gin Ganga)

![Baddegama](images/stations/baddegama.png)

### Magura (Kalu Ganga)

![Magura](images/stations/magura.png)

### Moragaswewa (Deduru Oya)

![Moragaswewa](images/stations/moragaswewa.png)

### Nagalagam Street (Kelani Ganga)

![Nagalagam Street](images/stations/nagalagam-street.png)

### Putupaula (Kalu Ganga)

![Putupaula](images/stations/putupaula.png)

### Thanamalwila (Kirindi Oya)

![Thanamalwila](images/stations/thanamalwila.png)

### Katharagama (Menik Ganga)

![Katharagama](images/stations/katharagama.png)

### Wellawaya (Kirindi Oya)

![Wellawaya](images/stations/wellawaya.png)

### Yaka Wewa (Ma Oya)

![Yaka Wewa](images/stations/yaka-wewa.png)

### Pitabeddara (Nilwala Ganga)

![Pitabeddara](images/stations/pitabeddara.png)

### Norwood (Kelani Ganga)

![Norwood](images/stations/norwood.png)

### Padiyathalawa (Maduru Oya)

![Padiyathalawa](images/stations/padiyathalawa.png)

### Dunamale (Aththanagalu Oya)

![Dunamale](images/stations/dunamale.png)

### Badalgama (Maha Oya)

![Badalgama](images/stations/badalgama.png)

### Holombuwa (Kelani Ganga)

![Holombuwa](images/stations/holombuwa.png)

### Thanthirimale (Malwathu Oya)

![Thanthirimale](images/stations/thanthirimale.png)

### Kalawellawa (Millakanda) (Kalu Ganga)

![Kalawellawa (Millakanda)](images/stations/kalawellawa-(millakanda).png)

### Galgamuwa (Mee Oya)

![Galgamuwa](images/stations/galgamuwa.png)

### Kithulgala (Kelani Ganga)

![Kithulgala](images/stations/kithulgala.png)

### Thaldena (Mahaweli Ganga)

![Thaldena](images/stations/thaldena.png)

### Kuda Oya (Kirindi Oya)

![Kuda Oya](images/stations/kuda-oya.png)

### Giriulla (Maha Oya)

![Giriulla](images/stations/giriulla.png)

### Nawalapitiya (Mahaweli Ganga)

![Nawalapitiya](images/stations/nawalapitiya.png)

### Rathnapura (Kalu Ganga)

![Rathnapura](images/stations/rathnapura.png)

### Peradeniya (Mahaweli Ganga)

![Peradeniya](images/stations/peradeniya.png)

### Deraniyagala (Kelani Ganga)

![Deraniyagala](images/stations/deraniyagala.png)

### Urawa (Nilwala Ganga)

![Urawa](images/stations/urawa.png)

![Maintainer](https://img.shields.io/badge/maintainer-nuuuwan-red)
![MadeWith](https://img.shields.io/badge/made_with-python-blue)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)