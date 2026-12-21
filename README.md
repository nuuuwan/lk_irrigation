# lk_irrigation 🇱🇰

![Status: Live](https://img.shields.io/badge/status-live-brightgreen)
![LastUpdated](https://img.shields.io/badge/last_updated-2026--12--22_00:21:40-green)

Realtime Data about *River Water Levels* in Sri Lanka, from the [Irrigation Deptartment](https://www.irrigation.gov.lk)'s [Hydrology and Disaster Management](https://www.irrigation.gov.lk/web/index.php?option=com_content&view=article&id=27&Itemid=128&lang=en) Division.

- [Complete Dataset](data/rwlds) with **349,001 measurements** from **39** stations.
- [Scrape and load logic](src/lk_irrigation/rwld/RiverWaterLevelDataLoadMixin.py)
- [Original Data source](https://www.arcgis.com/apps/dashboards/2cffe83c9ff5497d97375498bdf3ff38)

🇱🇰 River water alerts: No active alerts.
Source: Sri Lanka Irrigation Department https://www.irrigation.gov.lk
Repo: https://github.com/nuuuwan/lk_irrigation
## River Water Level Map

![River Water Level Map](images/map.png)

## Latest measurements

*There were **35** measurements in the last **1 hour**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-22 00:21:40 | Putupaula (Kalu Ganga) | 0.49 | 🟢 Normal | 0.035 | 🔺 Rising |
| 2026-12-22 00:19:17 | Magura (Kalu Ganga) | 1.17 | 🟢 Normal | 0.000 |  |
| 2026-12-22 00:13:55 | Thawalama (Gin Ganga) | 1.42 | 🟢 Normal | -0.009 |  |
| 2026-12-22 00:12:41 | Norwood (Kelani Ganga) | 0.71 | 🟢 Normal | 0.000 |  |
| 2026-12-22 00:11:16 | Urawa (Nilwala Ganga) | 0.85 | 🟢 Normal | -0.009 |  |
| 2026-12-22 00:11:02 | Holombuwa (Kelani Ganga) | 0.54 | 🟢 Normal | 0.000 |  |
| 2026-12-22 00:09:54 | Thaldena (Mahaweli Ganga) | 0.75 | 🟢 Normal | 0.000 |  |
| 2026-12-22 00:08:30 | Kithulgala (Kelani Ganga) | 1.70 | 🟢 Normal | 0.049 | 🔺 Rising |
| 2026-12-22 00:08:17 | Thalgahagoda (Nilwala Ganga) | 0.46 | 🟢 Normal | -0.033 |  |
| 2026-12-22 00:07:12 | Baddegama (Gin Ganga) | 1.06 | 🟢 Normal | 0.000 |  |
| 2026-12-22 00:06:59 | Panadugama (Nilwala Ganga) | 3.11 | 🟢 Normal | -0.006 |  |
| 2026-12-22 00:05:58 | Padiyathalawa (Maduru Oya) | 0.99 | 🟢 Normal | 0.000 |  |
| 2026-12-22 00:05:28 | Hanwella (Kelani Ganga) | 1.08 | 🟢 Normal | -0.028 |  |
| 2026-12-22 00:05:06 | Thanamalwila (Kirindi Oya) | 1.03 | 🟢 Normal | 0.015 | 🔺 Rising |
| 2026-12-22 00:03:56 | Kuda Oya (Kirindi Oya) | 1.45 | 🟢 Normal | -0.010 |  |
| 2026-12-22 00:03:53 | Ellagawa (Kalu Ganga) | 4.58 | 🟢 Normal | 0.000 |  |
| 2026-12-22 00:03:44 | Pitabeddara (Nilwala Ganga) | 1.02 | 🟢 Normal | 0.000 |  |
| 2026-12-22 00:03:42 | Katharagama (Menik Ganga) | 0.43 | 🟢 Normal | 0.000 |  |
| 2026-12-22 00:03:39 | Glencourse (Kelani Ganga) | 9.44 | 🟢 Normal | 0.089 | 🔺 Rising |
| 2026-12-22 00:03:23 | Siyambalanduwa (Heda Oya) | 0.80 | 🟢 Normal | 0.000 |  |
| 2026-12-22 00:03:14 | Giriulla (Maha Oya) | 1.28 | 🟢 Normal | 0.000 |  |
| 2026-12-22 00:03:05 | Yaka Wewa (Ma Oya) | 0.56 | 🟢 Normal | 0.000 |  |
| 2026-12-22 00:03:05 | Nagalagam Street (Kelani Ganga) | 0.64 | 🟢 Normal | 0.098 | 🔺 Rising |
| 2026-12-22 00:03:01 | Deraniyagala (Kelani Ganga) | 0.53 | 🟢 Normal | 0.050 | 🔺 Rising |
| 2026-12-22 00:02:51 | Wellawaya (Kirindi Oya) | 0.98 | 🟢 Normal | 0.000 |  |
| 2026-12-22 00:02:36 | Kalawellawa (Millakanda) (Kalu Ganga) | 1.94 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-22 00:02:30 | Dunamale (Aththanagalu Oya) | 1.03 | 🟢 Normal | 0.000 |  |
| 2026-12-22 00:02:29 | Nawalapitiya (Mahaweli Ganga) | 1.04 | 🟢 Normal | 0.000 |  |
| 2026-12-22 00:02:15 | Badalgama (Maha Oya) | 2.49 | 🟢 Normal | 0.000 |  |
| 2026-12-22 00:02:11 | Katharagama (Menik Ganga) | 0.43 | 🟢 Normal | 0.000 |  |
| 2026-12-22 00:02:09 | Manampitiya (Mahaweli Ganga) | 2.33 | 🟢 Normal | -0.010 |  |
| 2026-12-22 00:01:48 | Peradeniya (Mahaweli Ganga) | 2.30 | 🟢 Normal | -0.021 |  |
| 2026-12-22 00:01:36 | Moraketiya (Walawe Ganga) | 1.70 | 🟢 Normal | 0.000 |  |
| 2026-12-22 00:01:20 | Moragaswewa (Deduru Oya) | 1.13 | 🟢 Normal | 0.000 |  |
| 2026-12-22 00:01:06 | Nakkala (Kumbukkan Oya) | 1.13 | 🟢 Normal | 0.000 |  |

## Latest by Station

*⌛ = Latest measurement is older than **24 hours**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-22 00:03:05 | Nagalagam Street (Kelani Ganga) | 0.64 | 🟢 Normal | 0.098 | 🔺 Rising |
| 2026-12-22 00:03:39 | Glencourse (Kelani Ganga) | 9.44 | 🟢 Normal | 0.089 | 🔺 Rising |
| 2026-12-22 00:03:01 | Deraniyagala (Kelani Ganga) | 0.53 | 🟢 Normal | 0.050 | 🔺 Rising |
| 2026-12-22 00:08:30 | Kithulgala (Kelani Ganga) | 1.70 | 🟢 Normal | 0.049 | 🔺 Rising |
| 2026-12-22 00:21:40 | Putupaula (Kalu Ganga) | 0.49 | 🟢 Normal | 0.035 | 🔺 Rising |
| 2026-12-22 00:05:06 | Thanamalwila (Kirindi Oya) | 1.03 | 🟢 Normal | 0.015 | 🔺 Rising |
| 2026-12-22 00:02:36 | Kalawellawa (Millakanda) (Kalu Ganga) | 1.94 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-22 00:02:51 | Wellawaya (Kirindi Oya) | 0.98 | 🟢 Normal | 0.000 |  |
| 2026-12-22 00:01:06 | Nakkala (Kumbukkan Oya) | 1.13 | 🟢 Normal | 0.000 |  |
| 2026-12-22 00:01:20 | Moragaswewa (Deduru Oya) | 1.13 | 🟢 Normal | 0.000 |  |
| 2026-12-22 00:02:29 | Nawalapitiya (Mahaweli Ganga) | 1.04 | 🟢 Normal | 0.000 |  |
| 2026-12-22 00:03:05 | Yaka Wewa (Ma Oya) | 0.56 | 🟢 Normal | 0.000 |  |
| 2026-12-22 00:03:14 | Giriulla (Maha Oya) | 1.28 | 🟢 Normal | 0.000 |  |
| 2026-12-21 21:12:57 | Horowpothana (Yan Oya) | 2.12 | 🟢 Normal | 0.000 |  |
| 2026-12-21 18:04:54 | Galgamuwa (Mee Oya) | 0.35 | 🟢 Normal | 0.000 |  |
| 2026-12-22 00:19:17 | Magura (Kalu Ganga) | 1.17 | 🟢 Normal | 0.000 |  |
| 2026-12-22 00:03:44 | Pitabeddara (Nilwala Ganga) | 1.02 | 🟢 Normal | 0.000 |  |
| 2026-12-22 00:12:41 | Norwood (Kelani Ganga) | 0.71 | 🟢 Normal | 0.000 |  |
| 2026-12-22 00:03:53 | Ellagawa (Kalu Ganga) | 4.58 | 🟢 Normal | 0.000 |  |
| 2026-12-22 00:07:12 | Baddegama (Gin Ganga) | 1.06 | 🟢 Normal | 0.000 |  |
| 2026-12-22 00:05:58 | Padiyathalawa (Maduru Oya) | 0.99 | 🟢 Normal | 0.000 |  |
| 2026-12-22 00:01:36 | Moraketiya (Walawe Ganga) | 1.70 | 🟢 Normal | 0.000 |  |
| 2026-12-22 00:03:23 | Siyambalanduwa (Heda Oya) | 0.80 | 🟢 Normal | 0.000 |  |
| 2026-12-22 00:02:30 | Dunamale (Aththanagalu Oya) | 1.03 | 🟢 Normal | 0.000 |  |
| 2026-12-22 00:09:54 | Thaldena (Mahaweli Ganga) | 0.75 | 🟢 Normal | 0.000 |  |
| 2026-12-22 00:03:42 | Katharagama (Menik Ganga) | 0.43 | 🟢 Normal | 0.000 |  |
| 2026-12-22 00:02:15 | Badalgama (Maha Oya) | 2.49 | 🟢 Normal | 0.000 |  |
| 2026-12-22 00:11:02 | Holombuwa (Kelani Ganga) | 0.54 | 🟢 Normal | 0.000 |  |
| 2026-12-21 23:28:27 | Rathnapura (Kalu Ganga) | 1.12 | 🟢 Normal | 0.000 |  |
| 2026-12-22 00:06:59 | Panadugama (Nilwala Ganga) | 3.11 | 🟢 Normal | -0.006 |  |
| 2026-12-22 00:11:16 | Urawa (Nilwala Ganga) | 0.85 | 🟢 Normal | -0.009 |  |
| 2026-12-22 00:13:55 | Thawalama (Gin Ganga) | 1.42 | 🟢 Normal | -0.009 |  |
| 2026-12-22 00:03:56 | Kuda Oya (Kirindi Oya) | 1.45 | 🟢 Normal | -0.010 |  |
| 2026-12-22 00:02:09 | Manampitiya (Mahaweli Ganga) | 2.33 | 🟢 Normal | -0.010 |  |
| 2026-12-21 18:02:26 | Thanthirimale (Malwathu Oya) | 1.38 | 🟢 Normal | -0.020 |  |
| 2026-12-22 00:01:48 | Peradeniya (Mahaweli Ganga) | 2.30 | 🟢 Normal | -0.021 |  |
| 2026-12-22 00:05:28 | Hanwella (Kelani Ganga) | 1.08 | 🟢 Normal | -0.028 |  |
| 2026-12-22 00:08:17 | Thalgahagoda (Nilwala Ganga) | 0.46 | 🟢 Normal | -0.033 |  |
| 2026-12-21 18:03:03 | Weraganthota (Mahaweli Ganga) | -1.62 | 🟢 Normal | -0.041 |  |

## River Water Level Charts by Station

### Nagalagam Street (Kelani Ganga)

![Nagalagam Street](images/stations/nagalagam-street.png)

### Glencourse (Kelani Ganga)

![Glencourse](images/stations/glencourse.png)

### Deraniyagala (Kelani Ganga)

![Deraniyagala](images/stations/deraniyagala.png)

### Kithulgala (Kelani Ganga)

![Kithulgala](images/stations/kithulgala.png)

### Putupaula (Kalu Ganga)

![Putupaula](images/stations/putupaula.png)

### Thanamalwila (Kirindi Oya)

![Thanamalwila](images/stations/thanamalwila.png)

### Kalawellawa (Millakanda) (Kalu Ganga)

![Kalawellawa (Millakanda)](images/stations/kalawellawa-(millakanda).png)

### Wellawaya (Kirindi Oya)

![Wellawaya](images/stations/wellawaya.png)

### Nakkala (Kumbukkan Oya)

![Nakkala](images/stations/nakkala.png)

### Moragaswewa (Deduru Oya)

![Moragaswewa](images/stations/moragaswewa.png)

### Nawalapitiya (Mahaweli Ganga)

![Nawalapitiya](images/stations/nawalapitiya.png)

### Yaka Wewa (Ma Oya)

![Yaka Wewa](images/stations/yaka-wewa.png)

### Giriulla (Maha Oya)

![Giriulla](images/stations/giriulla.png)

### Horowpothana (Yan Oya)

![Horowpothana](images/stations/horowpothana.png)

### Galgamuwa (Mee Oya)

![Galgamuwa](images/stations/galgamuwa.png)

### Magura (Kalu Ganga)

![Magura](images/stations/magura.png)

### Pitabeddara (Nilwala Ganga)

![Pitabeddara](images/stations/pitabeddara.png)

### Norwood (Kelani Ganga)

![Norwood](images/stations/norwood.png)

### Ellagawa (Kalu Ganga)

![Ellagawa](images/stations/ellagawa.png)

### Baddegama (Gin Ganga)

![Baddegama](images/stations/baddegama.png)

### Padiyathalawa (Maduru Oya)

![Padiyathalawa](images/stations/padiyathalawa.png)

### Moraketiya (Walawe Ganga)

![Moraketiya](images/stations/moraketiya.png)

### Siyambalanduwa (Heda Oya)

![Siyambalanduwa](images/stations/siyambalanduwa.png)

### Dunamale (Aththanagalu Oya)

![Dunamale](images/stations/dunamale.png)

### Thaldena (Mahaweli Ganga)

![Thaldena](images/stations/thaldena.png)

### Katharagama (Menik Ganga)

![Katharagama](images/stations/katharagama.png)

### Badalgama (Maha Oya)

![Badalgama](images/stations/badalgama.png)

### Holombuwa (Kelani Ganga)

![Holombuwa](images/stations/holombuwa.png)

### Rathnapura (Kalu Ganga)

![Rathnapura](images/stations/rathnapura.png)

### Panadugama (Nilwala Ganga)

![Panadugama](images/stations/panadugama.png)

### Urawa (Nilwala Ganga)

![Urawa](images/stations/urawa.png)

### Thawalama (Gin Ganga)

![Thawalama](images/stations/thawalama.png)

### Kuda Oya (Kirindi Oya)

![Kuda Oya](images/stations/kuda-oya.png)

### Manampitiya (Mahaweli Ganga)

![Manampitiya](images/stations/manampitiya.png)

### Thanthirimale (Malwathu Oya)

![Thanthirimale](images/stations/thanthirimale.png)

### Peradeniya (Mahaweli Ganga)

![Peradeniya](images/stations/peradeniya.png)

### Hanwella (Kelani Ganga)

![Hanwella](images/stations/hanwella.png)

### Thalgahagoda (Nilwala Ganga)

![Thalgahagoda](images/stations/thalgahagoda.png)

### Weraganthota (Mahaweli Ganga)

![Weraganthota](images/stations/weraganthota.png)

![Maintainer](https://img.shields.io/badge/maintainer-nuuuwan-red)
![MadeWith](https://img.shields.io/badge/made_with-python-blue)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)