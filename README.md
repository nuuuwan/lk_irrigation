# lk_irrigation 🇱🇰

![Status: Live](https://img.shields.io/badge/status-live-brightgreen)
![LastUpdated](https://img.shields.io/badge/last_updated-2026--12--09_20:06:21-green)

Realtime Data about *River Water Levels* in Sri Lanka, from the [Irrigation Deptartment](https://www.irrigation.gov.lk)'s [Hydrology and Disaster Management](https://www.irrigation.gov.lk/web/index.php?option=com_content&view=article&id=27&Itemid=128&lang=en) Division.

- [Complete Dataset](data/rwlds) with **338,117 measurements** from **39** stations.
- [Scrape and load logic](src/lk_irrigation/rwld/RiverWaterLevelDataLoadMixin.py)
- [Original Data source](https://www.arcgis.com/apps/dashboards/2cffe83c9ff5497d97375498bdf3ff38)

🇱🇰 River water alerts: 🟠 Manampitiya — Minor Flood; 🟠 Moragaswewa — Minor Flood; 🟡 Thanthirimale — Alert; 🟡 Horowpothana — Alert; 🟡 Thalgahagoda — Alert…
Source: Sri Lanka Irrigation Department https://www.irrigation.gov.lk
Repo: https://github.com/nuuuwan/lk_irrigation
## River Water Level Map

![River Water Level Map](images/map.png)

## Latest measurements

*There were **26** measurements in the last **1 hour**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-09 20:06:21 | Moraketiya (Walawe Ganga) | 2.69 | 🟢 Normal | 0.019 | 🔺 Rising |
| 2026-12-09 20:06:08 | Nagalagam Street (Kelani Ganga) | 0.27 | 🟢 Normal | 0.000 |  |
| 2026-12-09 20:05:26 | Pitabeddara (Nilwala Ganga) | 1.34 | 🟢 Normal | -0.022 |  |
| 2026-12-09 20:04:46 | Katharagama (Menik Ganga) | 2.04 | 🟢 Normal | 0.000 |  |
| 2026-12-09 20:03:52 | Siyambalanduwa (Heda Oya) | 2.65 | 🟢 Normal | -0.062 |  |
| 2026-12-09 20:03:48 | Norwood (Kelani Ganga) | 0.99 | 🟢 Normal | 0.020 | 🔺 Rising |
| 2026-12-09 20:03:34 | Ellagawa (Kalu Ganga) | 5.57 | 🟢 Normal | 0.030 | 🔺 Rising |
| 2026-12-09 20:03:27 | Holombuwa (Kelani Ganga) | 1.42 | 🟢 Normal | -0.041 |  |
| 2026-12-09 20:03:19 | Peradeniya (Mahaweli Ganga) | 3.90 | 🟢 Normal | 0.000 |  |
| 2026-12-09 20:03:08 | Wellawaya (Kirindi Oya) | 1.38 | 🟢 Normal | -0.100 |  |
| 2026-12-09 20:03:07 | Giriulla (Maha Oya) | 3.64 | 🟢 Normal | -0.040 |  |
| 2026-12-09 20:02:28 | Padiyathalawa (Maduru Oya) | 2.40 | 🟢 Normal | -0.102 |  |
| 2026-12-09 20:02:24 | Hanwella (Kelani Ganga) | 2.59 | 🟢 Normal | -0.030 |  |
| 2026-12-09 20:02:21 | Dunamale (Aththanagalu Oya) | 2.42 | 🟢 Normal | -0.020 |  |
| 2026-12-09 20:02:13 | Thaldena (Mahaweli Ganga) | 1.79 | 🟢 Normal | -0.092 |  |
| 2026-12-09 20:02:12 | Deraniyagala (Kelani Ganga) | 0.78 | 🟢 Normal | -0.021 |  |
| 2026-12-09 20:02:04 | Kithulgala (Kelani Ganga) | 1.85 | 🟢 Normal | -0.203 |  |
| 2026-12-09 20:02:03 | Thanamalwila (Kirindi Oya) | 1.71 | 🟢 Normal | 0.000 |  |
| 2026-12-09 20:02:01 | Yaka Wewa (Ma Oya) | 0.63 | 🟢 Normal | 0.000 |  |
| 2026-12-09 20:02:01 | Nakkala (Kumbukkan Oya) | 2.90 | 🟢 Normal | -0.198 |  |
| 2026-12-09 20:01:37 | Kalawellawa (Millakanda) (Kalu Ganga) | 2.35 | 🟢 Normal | 0.030 | 🔺 Rising |
| 2026-12-09 20:01:24 | Glencourse (Kelani Ganga) | 10.65 | 🟢 Normal | -0.041 |  |
| 2026-12-09 20:01:18 | Kuda Oya (Kirindi Oya) | 1.85 | 🟢 Normal | 0.000 |  |
| 2026-12-09 20:00:51 | Magura (Kalu Ganga) | 1.63 | 🟢 Normal | 0.000 |  |
| 2026-12-09 20:00:13 | Nawalapitiya (Mahaweli Ganga) | 1.52 | 🟢 Normal | -0.010 |  |
| 2026-12-09 19:35:16 | Urawa (Nilwala Ganga) | 0.90 | 🟢 Normal | 0.000 |  |

## Latest by Station

*⌛ = Latest measurement is older than **24 hours**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-09 18:09:04 | Manampitiya (Mahaweli Ganga) | 5.71 | 🟠 Minor Flood | 0.010 | 🔺 Rising |
| 2026-12-09 19:01:17 | Moragaswewa (Deduru Oya) | 6.97 | 🟠 Minor Flood | -0.062 |  |
| 2026-12-09 18:01:23 | Thanthirimale (Malwathu Oya) | 5.26 | 🟡 Alert | 0.020 | 🔺 Rising |
| 2026-12-09 19:22:50 | Horowpothana (Yan Oya) | 7.48 | 🟡 Alert | 0.000 |  |
| 2026-12-09 18:00:44 | Thalgahagoda (Nilwala Ganga) | 1.59 | 🟡 Alert | 0.000 |  |
| 2026-12-09 18:02:25 | Galgamuwa (Mee Oya) | 5.18 | 🟡 Alert | -0.118 |  |
| 2026-12-09 19:10:09 | Rathnapura (Kalu Ganga) | 2.62 | 🟢 Normal | 0.284 | 🔺 Rising |
| 2026-12-09 20:03:34 | Ellagawa (Kalu Ganga) | 5.57 | 🟢 Normal | 0.030 | 🔺 Rising |
| 2026-12-09 20:01:37 | Kalawellawa (Millakanda) (Kalu Ganga) | 2.35 | 🟢 Normal | 0.030 | 🔺 Rising |
| 2026-12-09 20:03:48 | Norwood (Kelani Ganga) | 0.99 | 🟢 Normal | 0.020 | 🔺 Rising |
| 2026-12-09 20:06:21 | Moraketiya (Walawe Ganga) | 2.69 | 🟢 Normal | 0.019 | 🔺 Rising |
| 2026-12-09 20:02:01 | Yaka Wewa (Ma Oya) | 0.63 | 🟢 Normal | 0.000 |  |
| 2026-12-09 20:00:51 | Magura (Kalu Ganga) | 1.63 | 🟢 Normal | 0.000 |  |
| 2026-12-09 20:06:08 | Nagalagam Street (Kelani Ganga) | 0.27 | 🟢 Normal | 0.000 |  |
| 2026-12-09 20:04:46 | Katharagama (Menik Ganga) | 2.04 | 🟢 Normal | 0.000 |  |
| 2026-12-09 20:03:19 | Peradeniya (Mahaweli Ganga) | 3.90 | 🟢 Normal | 0.000 |  |
| 2026-12-09 19:35:16 | Urawa (Nilwala Ganga) | 0.90 | 🟢 Normal | 0.000 |  |
| 2026-12-09 20:01:18 | Kuda Oya (Kirindi Oya) | 1.85 | 🟢 Normal | 0.000 |  |
| 2026-12-09 20:02:03 | Thanamalwila (Kirindi Oya) | 1.71 | 🟢 Normal | 0.000 |  |
| 2026-12-09 20:00:13 | Nawalapitiya (Mahaweli Ganga) | 1.52 | 🟢 Normal | -0.010 |  |
| 2026-12-09 20:02:21 | Dunamale (Aththanagalu Oya) | 2.42 | 🟢 Normal | -0.020 |  |
| 2026-12-09 19:05:58 | Thawalama (Gin Ganga) | 1.87 | 🟢 Normal | -0.020 |  |
| 2026-12-09 20:02:12 | Deraniyagala (Kelani Ganga) | 0.78 | 🟢 Normal | -0.021 |  |
| 2026-12-09 20:05:26 | Pitabeddara (Nilwala Ganga) | 1.34 | 🟢 Normal | -0.022 |  |
| 2026-12-09 20:02:24 | Hanwella (Kelani Ganga) | 2.59 | 🟢 Normal | -0.030 |  |
| 2026-12-09 19:01:26 | Panadugama (Nilwala Ganga) | 4.35 | 🟢 Normal | -0.031 |  |
| 2026-12-09 19:12:32 | Badalgama (Maha Oya) | 4.40 | 🟢 Normal | -0.034 |  |
| 2026-12-09 20:03:07 | Giriulla (Maha Oya) | 3.64 | 🟢 Normal | -0.040 |  |
| 2026-12-09 20:03:27 | Holombuwa (Kelani Ganga) | 1.42 | 🟢 Normal | -0.041 |  |
| 2026-12-09 20:01:24 | Glencourse (Kelani Ganga) | 10.65 | 🟢 Normal | -0.041 |  |
| 2026-12-09 19:06:43 | Baddegama (Gin Ganga) | 1.50 | 🟢 Normal | -0.041 |  |
| 2026-12-09 20:03:52 | Siyambalanduwa (Heda Oya) | 2.65 | 🟢 Normal | -0.062 |  |
| 2026-12-09 19:08:22 | Putupaula (Kalu Ganga) | 0.50 | 🟢 Normal | -0.080 |  |
| 2026-12-09 20:02:13 | Thaldena (Mahaweli Ganga) | 1.79 | 🟢 Normal | -0.092 |  |
| 2026-12-09 20:03:08 | Wellawaya (Kirindi Oya) | 1.38 | 🟢 Normal | -0.100 |  |
| 2026-12-09 20:02:28 | Padiyathalawa (Maduru Oya) | 2.40 | 🟢 Normal | -0.102 |  |
| 2026-12-09 20:02:01 | Nakkala (Kumbukkan Oya) | 2.90 | 🟢 Normal | -0.198 |  |
| 2026-12-09 20:02:04 | Kithulgala (Kelani Ganga) | 1.85 | 🟢 Normal | -0.203 |  |
| 2026-12-09 18:01:31 | Weraganthota (Mahaweli Ganga) | 3.95 | 🟢 Normal | -0.278 |  |

## River Water Level Charts by Station

### Manampitiya (Mahaweli Ganga)

![Manampitiya](images/stations/manampitiya.png)

### Moragaswewa (Deduru Oya)

![Moragaswewa](images/stations/moragaswewa.png)

### Thanthirimale (Malwathu Oya)

![Thanthirimale](images/stations/thanthirimale.png)

### Horowpothana (Yan Oya)

![Horowpothana](images/stations/horowpothana.png)

### Thalgahagoda (Nilwala Ganga)

![Thalgahagoda](images/stations/thalgahagoda.png)

### Galgamuwa (Mee Oya)

![Galgamuwa](images/stations/galgamuwa.png)

### Rathnapura (Kalu Ganga)

![Rathnapura](images/stations/rathnapura.png)

### Ellagawa (Kalu Ganga)

![Ellagawa](images/stations/ellagawa.png)

### Kalawellawa (Millakanda) (Kalu Ganga)

![Kalawellawa (Millakanda)](images/stations/kalawellawa-(millakanda).png)

### Norwood (Kelani Ganga)

![Norwood](images/stations/norwood.png)

### Moraketiya (Walawe Ganga)

![Moraketiya](images/stations/moraketiya.png)

### Yaka Wewa (Ma Oya)

![Yaka Wewa](images/stations/yaka-wewa.png)

### Magura (Kalu Ganga)

![Magura](images/stations/magura.png)

### Nagalagam Street (Kelani Ganga)

![Nagalagam Street](images/stations/nagalagam-street.png)

### Katharagama (Menik Ganga)

![Katharagama](images/stations/katharagama.png)

### Peradeniya (Mahaweli Ganga)

![Peradeniya](images/stations/peradeniya.png)

### Urawa (Nilwala Ganga)

![Urawa](images/stations/urawa.png)

### Kuda Oya (Kirindi Oya)

![Kuda Oya](images/stations/kuda-oya.png)

### Thanamalwila (Kirindi Oya)

![Thanamalwila](images/stations/thanamalwila.png)

### Nawalapitiya (Mahaweli Ganga)

![Nawalapitiya](images/stations/nawalapitiya.png)

### Dunamale (Aththanagalu Oya)

![Dunamale](images/stations/dunamale.png)

### Thawalama (Gin Ganga)

![Thawalama](images/stations/thawalama.png)

### Deraniyagala (Kelani Ganga)

![Deraniyagala](images/stations/deraniyagala.png)

### Pitabeddara (Nilwala Ganga)

![Pitabeddara](images/stations/pitabeddara.png)

### Hanwella (Kelani Ganga)

![Hanwella](images/stations/hanwella.png)

### Panadugama (Nilwala Ganga)

![Panadugama](images/stations/panadugama.png)

### Badalgama (Maha Oya)

![Badalgama](images/stations/badalgama.png)

### Giriulla (Maha Oya)

![Giriulla](images/stations/giriulla.png)

### Holombuwa (Kelani Ganga)

![Holombuwa](images/stations/holombuwa.png)

### Glencourse (Kelani Ganga)

![Glencourse](images/stations/glencourse.png)

### Baddegama (Gin Ganga)

![Baddegama](images/stations/baddegama.png)

### Siyambalanduwa (Heda Oya)

![Siyambalanduwa](images/stations/siyambalanduwa.png)

### Putupaula (Kalu Ganga)

![Putupaula](images/stations/putupaula.png)

### Thaldena (Mahaweli Ganga)

![Thaldena](images/stations/thaldena.png)

### Wellawaya (Kirindi Oya)

![Wellawaya](images/stations/wellawaya.png)

### Padiyathalawa (Maduru Oya)

![Padiyathalawa](images/stations/padiyathalawa.png)

### Nakkala (Kumbukkan Oya)

![Nakkala](images/stations/nakkala.png)

### Kithulgala (Kelani Ganga)

![Kithulgala](images/stations/kithulgala.png)

### Weraganthota (Mahaweli Ganga)

![Weraganthota](images/stations/weraganthota.png)

![Maintainer](https://img.shields.io/badge/maintainer-nuuuwan-red)
![MadeWith](https://img.shields.io/badge/made_with-python-blue)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)