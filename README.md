# lk_irrigation 🇱🇰

![Status: Live](https://img.shields.io/badge/status-live-brightgreen)
![LastUpdated](https://img.shields.io/badge/last_updated-2026--12--12_03:02:57-green)

Realtime Data about *River Water Levels* in Sri Lanka, from the [Irrigation Deptartment](https://www.irrigation.gov.lk)'s [Hydrology and Disaster Management](https://www.irrigation.gov.lk/web/index.php?option=com_content&view=article&id=27&Itemid=128&lang=en) Division.

- [Complete Dataset](data/rwlds) with **340,111 measurements** from **39** stations.
- [Scrape and load logic](src/lk_irrigation/rwld/RiverWaterLevelDataLoadMixin.py)
- [Original Data source](https://www.arcgis.com/apps/dashboards/2cffe83c9ff5497d97375498bdf3ff38)

🇱🇰 River water alerts: 🟠 Thanthirimale — Minor Flood; 🟡 Manampitiya — Alert
Source: Sri Lanka Irrigation Department https://www.irrigation.gov.lk
Repo: https://github.com/nuuuwan/lk_irrigation
## River Water Level Map

![River Water Level Map](images/map.png)

## Latest measurements

*There were **18** measurements in the last **1 hour**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-12 03:02:57 | Deraniyagala (Kelani Ganga) | 0.59 | 🟢 Normal | 0.000 |  |
| 2026-12-12 03:02:44 | Horowpothana (Yan Oya) | 2.33 | 🟢 Normal | -0.010 |  |
| 2026-12-12 03:02:41 | Thawalama (Gin Ganga) | 1.87 | 🟢 Normal | -0.015 |  |
| 2026-12-12 03:02:40 | Thaldena (Mahaweli Ganga) | 1.00 | 🟢 Normal | 0.000 |  |
| 2026-12-12 03:02:30 | Giriulla (Maha Oya) | 1.79 | 🟢 Normal | -0.020 |  |
| 2026-12-12 03:02:29 | Thalgahagoda (Nilwala Ganga) | 0.73 | 🟢 Normal | -0.040 |  |
| 2026-12-12 03:02:29 | Pitabeddara (Nilwala Ganga) | 1.09 | 🟢 Normal | -0.005 |  |
| 2026-12-12 03:02:11 | Nagalagam Street (Kelani Ganga) | 0.61 | 🟢 Normal | 0.000 |  |
| 2026-12-12 03:02:11 | Moragaswewa (Deduru Oya) | 1.67 | 🟢 Normal | -0.034 |  |
| 2026-12-12 03:01:49 | Padiyathalawa (Maduru Oya) | 1.16 | 🟢 Normal | 0.000 |  |
| 2026-12-12 03:01:28 | Ellagawa (Kalu Ganga) | 4.94 | 🟢 Normal | -0.010 |  |
| 2026-12-12 03:01:17 | Kuda Oya (Kirindi Oya) | 1.62 | 🟢 Normal | -0.010 |  |
| 2026-12-12 03:01:16 | Glencourse (Kelani Ganga) | 9.97 | 🟢 Normal | 0.070 | 🔺 Rising |
| 2026-12-12 03:00:49 | Nawalapitiya (Mahaweli Ganga) | 1.25 | 🟢 Normal | -0.010 |  |
| 2026-12-12 03:00:39 | Nakkala (Kumbukkan Oya) | 1.59 | 🟢 Normal | -0.010 |  |
| 2026-12-12 03:00:06 | Siyambalanduwa (Heda Oya) | 1.08 | 🟢 Normal | -0.028 |  |
| 2026-12-12 02:38:47 | Siyambalanduwa (Heda Oya) | 1.09 | 🟢 Normal | -0.028 |  |
| 2026-12-12 02:34:00 | Panadugama (Nilwala Ganga) | 3.48 | 🟢 Normal | -0.007 |  |

## Latest by Station

*⌛ = Latest measurement is older than **24 hours**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-11 18:00:40 | Thanthirimale (Malwathu Oya) | 7.07 | 🟠 Minor Flood | -0.021 |  |
| 2026-12-12 02:11:16 | Manampitiya (Mahaweli Ganga) | 3.45 | 🟡 Alert | -0.026 |  |
| 2026-12-12 02:02:36 | Kithulgala (Kelani Ganga) | 1.81 | 🟢 Normal | 0.163 | 🔺 Rising |
| 2026-12-12 03:01:16 | Glencourse (Kelani Ganga) | 9.97 | 🟢 Normal | 0.070 | 🔺 Rising |
| 2026-12-12 02:10:17 | Putupaula (Kalu Ganga) | 0.58 | 🟢 Normal | 0.049 | 🔺 Rising |
| 2026-12-12 02:04:49 | Hanwella (Kelani Ganga) | 1.52 | 🟢 Normal | 0.019 | 🔺 Rising |
| 2026-12-12 02:01:13 | Wellawaya (Kirindi Oya) | 1.02 | 🟢 Normal | 0.000 |  |
| 2026-12-12 00:02:53 | Yaka Wewa (Ma Oya) | 0.59 | 🟢 Normal | 0.000 |  |
| 2026-12-12 03:02:57 | Deraniyagala (Kelani Ganga) | 0.59 | 🟢 Normal | 0.000 |  |
| 2026-12-12 03:01:49 | Padiyathalawa (Maduru Oya) | 1.16 | 🟢 Normal | 0.000 |  |
| 2026-12-12 03:02:11 | Nagalagam Street (Kelani Ganga) | 0.61 | 🟢 Normal | 0.000 |  |
| 2026-12-12 02:02:42 | Moraketiya (Walawe Ganga) | 1.06 | 🟢 Normal | 0.000 |  |
| 2026-12-12 02:10:11 | Dunamale (Aththanagalu Oya) | 1.47 | 🟢 Normal | 0.000 |  |
| 2026-12-12 03:02:40 | Thaldena (Mahaweli Ganga) | 1.00 | 🟢 Normal | 0.000 |  |
| 2026-12-12 02:04:42 | Katharagama (Menik Ganga) | 1.19 | 🟢 Normal | 0.000 |  |
| 2026-12-12 02:03:50 | Holombuwa (Kelani Ganga) | 0.84 | 🟢 Normal | 0.000 |  |
| 2026-12-12 02:06:53 | Urawa (Nilwala Ganga) | 0.80 | 🟢 Normal | 0.000 |  |
| 2026-12-12 00:06:11 | Kalawellawa (Millakanda) (Kalu Ganga) | 2.20 | 🟢 Normal | 0.000 |  |
| 2026-12-12 03:02:29 | Pitabeddara (Nilwala Ganga) | 1.09 | 🟢 Normal | -0.005 |  |
| 2026-12-12 02:34:00 | Panadugama (Nilwala Ganga) | 3.48 | 🟢 Normal | -0.007 |  |
| 2026-12-12 02:03:18 | Badalgama (Maha Oya) | 3.06 | 🟢 Normal | -0.010 |  |
| 2026-12-12 03:01:28 | Ellagawa (Kalu Ganga) | 4.94 | 🟢 Normal | -0.010 |  |
| 2026-12-12 03:01:17 | Kuda Oya (Kirindi Oya) | 1.62 | 🟢 Normal | -0.010 |  |
| 2026-12-12 03:00:39 | Nakkala (Kumbukkan Oya) | 1.59 | 🟢 Normal | -0.010 |  |
| 2026-12-12 03:00:49 | Nawalapitiya (Mahaweli Ganga) | 1.25 | 🟢 Normal | -0.010 |  |
| 2026-12-12 03:02:44 | Horowpothana (Yan Oya) | 2.33 | 🟢 Normal | -0.010 |  |
| 2026-12-12 02:08:29 | Rathnapura (Kalu Ganga) | 1.39 | 🟢 Normal | -0.010 |  |
| 2026-12-12 02:03:34 | Norwood (Kelani Ganga) | 0.81 | 🟢 Normal | -0.011 |  |
| 2026-12-12 03:02:41 | Thawalama (Gin Ganga) | 1.87 | 🟢 Normal | -0.015 |  |
| 2026-12-12 00:14:21 | Baddegama (Gin Ganga) | 1.15 | 🟢 Normal | -0.017 |  |
| 2026-12-12 02:01:43 | Thanamalwila (Kirindi Oya) | 1.04 | 🟢 Normal | -0.020 |  |
| 2026-12-12 03:02:30 | Giriulla (Maha Oya) | 1.79 | 🟢 Normal | -0.020 |  |
| 2026-12-12 03:00:06 | Siyambalanduwa (Heda Oya) | 1.08 | 🟢 Normal | -0.028 |  |
| 2026-12-12 03:02:11 | Moragaswewa (Deduru Oya) | 1.67 | 🟢 Normal | -0.034 |  |
| 2026-12-12 03:02:29 | Thalgahagoda (Nilwala Ganga) | 0.73 | 🟢 Normal | -0.040 |  |
| 2026-12-11 18:01:42 | Weraganthota (Mahaweli Ganga) | -0.24 | 🟢 Normal | -0.049 |  |
| 2026-12-11 18:02:53 | Galgamuwa (Mee Oya) | 1.68 | 🟢 Normal | -0.054 |  |
| 2026-12-12 02:00:59 | Peradeniya (Mahaweli Ganga) | 3.36 | 🟢 Normal | -0.059 |  |
| 2026-12-12 02:09:22 | Magura (Kalu Ganga) | 1.43 | 🟢 Normal | -36.000 |  |

## River Water Level Charts by Station

### Thanthirimale (Malwathu Oya)

![Thanthirimale](images/stations/thanthirimale.png)

### Manampitiya (Mahaweli Ganga)

![Manampitiya](images/stations/manampitiya.png)

### Kithulgala (Kelani Ganga)

![Kithulgala](images/stations/kithulgala.png)

### Glencourse (Kelani Ganga)

![Glencourse](images/stations/glencourse.png)

### Putupaula (Kalu Ganga)

![Putupaula](images/stations/putupaula.png)

### Hanwella (Kelani Ganga)

![Hanwella](images/stations/hanwella.png)

### Wellawaya (Kirindi Oya)

![Wellawaya](images/stations/wellawaya.png)

### Yaka Wewa (Ma Oya)

![Yaka Wewa](images/stations/yaka-wewa.png)

### Deraniyagala (Kelani Ganga)

![Deraniyagala](images/stations/deraniyagala.png)

### Padiyathalawa (Maduru Oya)

![Padiyathalawa](images/stations/padiyathalawa.png)

### Nagalagam Street (Kelani Ganga)

![Nagalagam Street](images/stations/nagalagam-street.png)

### Moraketiya (Walawe Ganga)

![Moraketiya](images/stations/moraketiya.png)

### Dunamale (Aththanagalu Oya)

![Dunamale](images/stations/dunamale.png)

### Thaldena (Mahaweli Ganga)

![Thaldena](images/stations/thaldena.png)

### Katharagama (Menik Ganga)

![Katharagama](images/stations/katharagama.png)

### Holombuwa (Kelani Ganga)

![Holombuwa](images/stations/holombuwa.png)

### Urawa (Nilwala Ganga)

![Urawa](images/stations/urawa.png)

### Kalawellawa (Millakanda) (Kalu Ganga)

![Kalawellawa (Millakanda)](images/stations/kalawellawa-(millakanda).png)

### Pitabeddara (Nilwala Ganga)

![Pitabeddara](images/stations/pitabeddara.png)

### Panadugama (Nilwala Ganga)

![Panadugama](images/stations/panadugama.png)

### Badalgama (Maha Oya)

![Badalgama](images/stations/badalgama.png)

### Ellagawa (Kalu Ganga)

![Ellagawa](images/stations/ellagawa.png)

### Kuda Oya (Kirindi Oya)

![Kuda Oya](images/stations/kuda-oya.png)

### Nakkala (Kumbukkan Oya)

![Nakkala](images/stations/nakkala.png)

### Nawalapitiya (Mahaweli Ganga)

![Nawalapitiya](images/stations/nawalapitiya.png)

### Horowpothana (Yan Oya)

![Horowpothana](images/stations/horowpothana.png)

### Rathnapura (Kalu Ganga)

![Rathnapura](images/stations/rathnapura.png)

### Norwood (Kelani Ganga)

![Norwood](images/stations/norwood.png)

### Thawalama (Gin Ganga)

![Thawalama](images/stations/thawalama.png)

### Baddegama (Gin Ganga)

![Baddegama](images/stations/baddegama.png)

### Thanamalwila (Kirindi Oya)

![Thanamalwila](images/stations/thanamalwila.png)

### Giriulla (Maha Oya)

![Giriulla](images/stations/giriulla.png)

### Siyambalanduwa (Heda Oya)

![Siyambalanduwa](images/stations/siyambalanduwa.png)

### Moragaswewa (Deduru Oya)

![Moragaswewa](images/stations/moragaswewa.png)

### Thalgahagoda (Nilwala Ganga)

![Thalgahagoda](images/stations/thalgahagoda.png)

### Weraganthota (Mahaweli Ganga)

![Weraganthota](images/stations/weraganthota.png)

### Galgamuwa (Mee Oya)

![Galgamuwa](images/stations/galgamuwa.png)

### Peradeniya (Mahaweli Ganga)

![Peradeniya](images/stations/peradeniya.png)

### Magura (Kalu Ganga)

![Magura](images/stations/magura.png)

![Maintainer](https://img.shields.io/badge/maintainer-nuuuwan-red)
![MadeWith](https://img.shields.io/badge/made_with-python-blue)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)