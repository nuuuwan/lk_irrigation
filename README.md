# lk_irrigation 🇱🇰

![Status: Live](https://img.shields.io/badge/status-live-brightgreen)
![LastUpdated](https://img.shields.io/badge/last_updated-2026--12--07_05:02:57-green)

Realtime Data about *River Water Levels* in Sri Lanka, from the [Irrigation Deptartment](https://www.irrigation.gov.lk)'s [Hydrology and Disaster Management](https://www.irrigation.gov.lk/web/index.php?option=com_content&view=article&id=27&Itemid=128&lang=en) Division.

- [Complete Dataset](data/rwlds) with **335,722 measurements** from **39** stations.
- [Scrape and load logic](src/lk_irrigation/rwld/RiverWaterLevelDataLoadMixin.py)
- [Original Data source](https://www.arcgis.com/apps/dashboards/2cffe83c9ff5497d97375498bdf3ff38)

🇱🇰 River water alerts: 🟠 Manampitiya — Minor Flood; 🟠 Panadugama — Minor Flood; 🟡 Horowpothana — Alert; 🟡 Thalgahagoda — Alert
Source: Sri Lanka Irrigation Department https://www.irrigation.gov.lk
Repo: https://github.com/nuuuwan/lk_irrigation
## River Water Level Map

![River Water Level Map](images/map.png)

## Latest measurements

*There were **17** measurements in the last **1 hour**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-07 05:02:57 | Panadugama (Nilwala Ganga) | 6.21 | 🟠 Minor Flood | -0.023 |  |
| 2026-12-07 05:02:34 | Putupaula (Kalu Ganga) | 0.88 | 🟢 Normal | 0.066 | 🔺 Rising |
| 2026-12-07 05:02:30 | Moraketiya (Walawe Ganga) | 2.08 | 🟢 Normal | -0.030 |  |
| 2026-12-07 05:01:59 | Giriulla (Maha Oya) | 2.80 | 🟢 Normal | -0.260 |  |
| 2026-12-07 05:01:48 | Yaka Wewa (Ma Oya) | 0.78 | 🟢 Normal | 0.000 |  |
| 2026-12-07 05:01:31 | Moragaswewa (Deduru Oya) | 4.18 | 🟢 Normal | -0.069 |  |
| 2026-12-07 05:01:21 | Yaka Wewa (Ma Oya) | 0.78 | 🟢 Normal | 0.000 |  |
| 2026-12-07 05:01:14 | Thawalama (Gin Ganga) | 2.99 | 🟢 Normal | -0.194 |  |
| 2026-12-07 05:01:13 | Padiyathalawa (Maduru Oya) | 2.30 | 🟢 Normal | 0.000 |  |
| 2026-12-07 05:01:01 | Siyambalanduwa (Heda Oya) | 4.03 | 🟢 Normal | 0.308 | 🔺 Rising |
| 2026-12-07 04:59:26 | Padiyathalawa (Maduru Oya) | 2.30 | 🟢 Normal | 0.000 |  |
| 2026-12-07 04:44:37 | Horowpothana (Yan Oya) | 6.08 | 🟡 Alert | 0.000 |  |
| 2026-12-07 04:43:31 | Giriulla (Maha Oya) | 2.88 | 🟢 Normal | -0.260 |  |
| 2026-12-07 04:36:27 | Panadugama (Nilwala Ganga) | 6.22 | 🟠 Minor Flood | -0.023 |  |
| 2026-12-07 04:35:26 | Putupaula (Kalu Ganga) | 0.85 | 🟢 Normal | 0.066 | 🔺 Rising |
| 2026-12-07 04:19:28 | Magura (Kalu Ganga) | 2.23 | 🟢 Normal | -0.057 |  |
| 2026-12-07 04:18:57 | Badalgama (Maha Oya) | 4.10 | 🟢 Normal | 0.082 | 🔺 Rising |

## Latest by Station

*⌛ = Latest measurement is older than **24 hours**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-07 04:07:08 | Manampitiya (Mahaweli Ganga) | 4.67 | 🟠 Minor Flood | 0.040 | 🔺 Rising |
| 2026-12-07 05:02:57 | Panadugama (Nilwala Ganga) | 6.21 | 🟠 Minor Flood | -0.023 |  |
| 2026-12-07 04:44:37 | Horowpothana (Yan Oya) | 6.08 | 🟡 Alert | 0.000 |  |
| 2026-12-07 04:01:43 | Thalgahagoda (Nilwala Ganga) | 1.60 | 🟡 Alert | 0.000 |  |
| 2026-12-06 18:02:00 | Weraganthota (Mahaweli Ganga) | 1.65 | 🟢 Normal | 0.921 | 🔺 Rising |
| 2026-12-07 05:01:01 | Siyambalanduwa (Heda Oya) | 4.03 | 🟢 Normal | 0.308 | 🔺 Rising |
| 2026-12-07 04:01:01 | Kalawellawa (Millakanda) (Kalu Ganga) | 3.41 | 🟢 Normal | 0.152 | 🔺 Rising |
| 2026-12-07 04:03:47 | Nakkala (Kumbukkan Oya) | 2.43 | 🟢 Normal | 0.102 | 🔺 Rising |
| 2026-12-07 04:18:57 | Badalgama (Maha Oya) | 4.10 | 🟢 Normal | 0.082 | 🔺 Rising |
| 2026-12-07 04:07:34 | Katharagama (Menik Ganga) | 0.30 | 🟢 Normal | 0.080 | 🔺 Rising |
| 2026-12-07 05:02:34 | Putupaula (Kalu Ganga) | 0.88 | 🟢 Normal | 0.066 | 🔺 Rising |
| 2026-12-07 04:04:31 | Hanwella (Kelani Ganga) | 2.50 | 🟢 Normal | 0.053 | 🔺 Rising |
| 2026-12-07 03:07:01 | Wellawaya (Kirindi Oya) | 1.22 | 🟢 Normal | 0.051 | 🔺 Rising |
| 2026-12-07 04:02:21 | Ellagawa (Kalu Ganga) | 6.15 | 🟢 Normal | 0.045 | 🔺 Rising |
| 2026-12-07 04:05:07 | Nawalapitiya (Mahaweli Ganga) | 1.43 | 🟢 Normal | 0.029 | 🔺 Rising |
| 2026-12-07 04:01:41 | Thanamalwila (Kirindi Oya) | 1.18 | 🟢 Normal | 0.011 | 🔺 Rising |
| 2026-12-07 04:05:30 | Baddegama (Gin Ganga) | 2.65 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-07 05:01:48 | Yaka Wewa (Ma Oya) | 0.78 | 🟢 Normal | 0.000 |  |
| 2026-12-07 05:01:13 | Padiyathalawa (Maduru Oya) | 2.30 | 🟢 Normal | 0.000 |  |
| 2026-12-07 04:02:41 | Dunamale (Aththanagalu Oya) | 2.02 | 🟢 Normal | 0.000 |  |
| 2026-12-07 04:01:17 | Holombuwa (Kelani Ganga) | 1.03 | 🟢 Normal | 0.000 |  |
| 2026-12-06 18:14:00 | Thanthirimale (Malwathu Oya) | 2.08 | 🟢 Normal | 0.000 |  |
| 2026-12-06 17:08:27 | Galgamuwa (Mee Oya) | 0.73 | 🟢 Normal | -0.018 |  |
| 2026-12-07 03:02:53 | Kuda Oya (Kirindi Oya) | 1.59 | 🟢 Normal | -0.020 |  |
| 2026-12-07 04:03:32 | Thaldena (Mahaweli Ganga) | 1.68 | 🟢 Normal | -0.021 |  |
| 2026-12-07 05:02:30 | Moraketiya (Walawe Ganga) | 2.08 | 🟢 Normal | -0.030 |  |
| 2026-12-07 04:02:37 | Deraniyagala (Kelani Ganga) | 0.75 | 🟢 Normal | -0.040 |  |
| 2026-12-07 04:19:28 | Magura (Kalu Ganga) | 2.23 | 🟢 Normal | -0.057 |  |
| 2026-12-07 04:10:09 | Nagalagam Street (Kelani Ganga) | 0.61 | 🟢 Normal | -0.059 |  |
| 2026-12-07 05:01:31 | Moragaswewa (Deduru Oya) | 4.18 | 🟢 Normal | -0.069 |  |
| 2026-12-07 04:05:31 | Rathnapura (Kalu Ganga) | 2.17 | 🟢 Normal | -0.075 |  |
| 2026-12-07 04:05:41 | Kithulgala (Kelani Ganga) | 1.48 | 🟢 Normal | -0.106 |  |
| 2026-12-07 04:01:07 | Glencourse (Kelani Ganga) | 10.80 | 🟢 Normal | -0.112 |  |
| 2026-12-07 04:05:40 | Peradeniya (Mahaweli Ganga) | 3.38 | 🟢 Normal | -0.140 |  |
| 2026-12-07 05:01:14 | Thawalama (Gin Ganga) | 2.99 | 🟢 Normal | -0.194 |  |
| 2026-12-07 05:01:59 | Giriulla (Maha Oya) | 2.80 | 🟢 Normal | -0.260 |  |
| 2026-12-07 04:01:05 | Pitabeddara (Nilwala Ganga) | 2.60 | 🟢 Normal | -0.407 |  |
| 2026-12-07 04:04:36 | Urawa (Nilwala Ganga) | 1.51 | 🟢 Normal | -0.630 |  |
| 2026-12-07 04:12:18 | Norwood (Kelani Ganga) | 0.94 | 🟢 Normal | -36.000 |  |

## River Water Level Charts by Station

### Manampitiya (Mahaweli Ganga)

![Manampitiya](images/stations/manampitiya.png)

### Panadugama (Nilwala Ganga)

![Panadugama](images/stations/panadugama.png)

### Horowpothana (Yan Oya)

![Horowpothana](images/stations/horowpothana.png)

### Thalgahagoda (Nilwala Ganga)

![Thalgahagoda](images/stations/thalgahagoda.png)

### Weraganthota (Mahaweli Ganga)

![Weraganthota](images/stations/weraganthota.png)

### Siyambalanduwa (Heda Oya)

![Siyambalanduwa](images/stations/siyambalanduwa.png)

### Kalawellawa (Millakanda) (Kalu Ganga)

![Kalawellawa (Millakanda)](images/stations/kalawellawa-(millakanda).png)

### Nakkala (Kumbukkan Oya)

![Nakkala](images/stations/nakkala.png)

### Badalgama (Maha Oya)

![Badalgama](images/stations/badalgama.png)

### Katharagama (Menik Ganga)

![Katharagama](images/stations/katharagama.png)

### Putupaula (Kalu Ganga)

![Putupaula](images/stations/putupaula.png)

### Hanwella (Kelani Ganga)

![Hanwella](images/stations/hanwella.png)

### Wellawaya (Kirindi Oya)

![Wellawaya](images/stations/wellawaya.png)

### Ellagawa (Kalu Ganga)

![Ellagawa](images/stations/ellagawa.png)

### Nawalapitiya (Mahaweli Ganga)

![Nawalapitiya](images/stations/nawalapitiya.png)

### Thanamalwila (Kirindi Oya)

![Thanamalwila](images/stations/thanamalwila.png)

### Baddegama (Gin Ganga)

![Baddegama](images/stations/baddegama.png)

### Yaka Wewa (Ma Oya)

![Yaka Wewa](images/stations/yaka-wewa.png)

### Padiyathalawa (Maduru Oya)

![Padiyathalawa](images/stations/padiyathalawa.png)

### Dunamale (Aththanagalu Oya)

![Dunamale](images/stations/dunamale.png)

### Holombuwa (Kelani Ganga)

![Holombuwa](images/stations/holombuwa.png)

### Thanthirimale (Malwathu Oya)

![Thanthirimale](images/stations/thanthirimale.png)

### Galgamuwa (Mee Oya)

![Galgamuwa](images/stations/galgamuwa.png)

### Kuda Oya (Kirindi Oya)

![Kuda Oya](images/stations/kuda-oya.png)

### Thaldena (Mahaweli Ganga)

![Thaldena](images/stations/thaldena.png)

### Moraketiya (Walawe Ganga)

![Moraketiya](images/stations/moraketiya.png)

### Deraniyagala (Kelani Ganga)

![Deraniyagala](images/stations/deraniyagala.png)

### Magura (Kalu Ganga)

![Magura](images/stations/magura.png)

### Nagalagam Street (Kelani Ganga)

![Nagalagam Street](images/stations/nagalagam-street.png)

### Moragaswewa (Deduru Oya)

![Moragaswewa](images/stations/moragaswewa.png)

### Rathnapura (Kalu Ganga)

![Rathnapura](images/stations/rathnapura.png)

### Kithulgala (Kelani Ganga)

![Kithulgala](images/stations/kithulgala.png)

### Glencourse (Kelani Ganga)

![Glencourse](images/stations/glencourse.png)

### Peradeniya (Mahaweli Ganga)

![Peradeniya](images/stations/peradeniya.png)

### Thawalama (Gin Ganga)

![Thawalama](images/stations/thawalama.png)

### Giriulla (Maha Oya)

![Giriulla](images/stations/giriulla.png)

### Pitabeddara (Nilwala Ganga)

![Pitabeddara](images/stations/pitabeddara.png)

### Urawa (Nilwala Ganga)

![Urawa](images/stations/urawa.png)

### Norwood (Kelani Ganga)

![Norwood](images/stations/norwood.png)

![Maintainer](https://img.shields.io/badge/maintainer-nuuuwan-red)
![MadeWith](https://img.shields.io/badge/made_with-python-blue)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)