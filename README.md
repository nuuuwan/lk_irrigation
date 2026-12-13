# lk_irrigation 🇱🇰

![Status: Live](https://img.shields.io/badge/status-live-brightgreen)
![LastUpdated](https://img.shields.io/badge/last_updated-2026--12--13_17:17:53-green)

Realtime Data about *River Water Levels* in Sri Lanka, from the [Irrigation Deptartment](https://www.irrigation.gov.lk)'s [Hydrology and Disaster Management](https://www.irrigation.gov.lk/web/index.php?option=com_content&view=article&id=27&Itemid=128&lang=en) Division.

- [Complete Dataset](data/rwlds) with **341,584 measurements** from **39** stations.
- [Scrape and load logic](src/lk_irrigation/rwld/RiverWaterLevelDataLoadMixin.py)
- [Original Data source](https://www.arcgis.com/apps/dashboards/2cffe83c9ff5497d97375498bdf3ff38)

🇱🇰 River water alerts: 🟠 Manampitiya — Minor Flood
Source: Sri Lanka Irrigation Department https://www.irrigation.gov.lk
Repo: https://github.com/nuuuwan/lk_irrigation
## River Water Level Map

![River Water Level Map](images/map.png)

## Latest measurements

*There were **39** measurements in the last **1 hour**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-13 17:17:53 | Magura (Kalu Ganga) | 2.01 | 🟢 Normal | 0.380 | 🔺 Rising |
| 2026-12-13 17:15:47 | Padiyathalawa (Maduru Oya) | 1.20 | 🟢 Normal | -0.041 |  |
| 2026-12-13 17:09:28 | Peradeniya (Mahaweli Ganga) | 3.24 | 🟢 Normal | 0.040 | 🔺 Rising |
| 2026-12-13 17:08:39 | Holombuwa (Kelani Ganga) | 0.73 | 🟢 Normal | 0.020 | 🔺 Rising |
| 2026-12-13 17:08:30 | Urawa (Nilwala Ganga) | 0.74 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-13 17:07:54 | Deraniyagala (Kelani Ganga) | 0.73 | 🟢 Normal | 0.000 |  |
| 2026-12-13 17:07:32 | Rathnapura (Kalu Ganga) | 1.68 | 🟢 Normal | 0.098 | 🔺 Rising |
| 2026-12-13 17:06:52 | Manampitiya (Mahaweli Ganga) | 4.55 | 🟠 Minor Flood | -0.073 |  |
| 2026-12-13 17:06:47 | Kalawellawa (Millakanda) (Kalu Ganga) | 2.51 | 🟢 Normal | 0.125 | 🔺 Rising |
| 2026-12-13 17:06:44 | Dunamale (Aththanagalu Oya) | 1.34 | 🟢 Normal | 0.000 |  |
| 2026-12-13 17:06:41 | Panadugama (Nilwala Ganga) | 3.40 | 🟢 Normal | -0.029 |  |
| 2026-12-13 17:05:53 | Moraketiya (Walawe Ganga) | 1.09 | 🟢 Normal | -0.010 |  |
| 2026-12-13 17:05:45 | Nawalapitiya (Mahaweli Ganga) | 1.41 | 🟢 Normal | 0.240 | 🔺 Rising |
| 2026-12-13 17:05:43 | Baddegama (Gin Ganga) | 1.32 | 🟢 Normal | -0.010 |  |
| 2026-12-13 17:05:12 | Nagalagam Street (Kelani Ganga) | 0.56 | 🟢 Normal | -0.047 |  |
| 2026-12-13 17:04:58 | Badalgama (Maha Oya) | 3.01 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-13 17:04:51 | Thalgahagoda (Nilwala Ganga) | 0.72 | 🟢 Normal | 0.031 | 🔺 Rising |
| 2026-12-13 17:04:45 | Galgamuwa (Mee Oya) | 1.08 | 🟢 Normal | 0.028 | 🔺 Rising |
| 2026-12-13 17:04:31 | Yaka Wewa (Ma Oya) | 0.58 | 🟢 Normal | 0.000 |  |
| 2026-12-13 17:04:21 | Thawalama (Gin Ganga) | 1.60 | 🟢 Normal | 0.020 | 🔺 Rising |
| 2026-12-13 17:03:56 | Ellagawa (Kalu Ganga) | 5.60 | 🟢 Normal | -0.048 |  |
| 2026-12-13 17:03:26 | Kuda Oya (Kirindi Oya) | 1.54 | 🟢 Normal | 0.000 |  |
| 2026-12-13 17:03:18 | Kithulgala (Kelani Ganga) | 1.82 | 🟢 Normal | 0.071 | 🔺 Rising |
| 2026-12-13 17:03:16 | Giriulla (Maha Oya) | 1.75 | 🟢 Normal | -0.020 |  |
| 2026-12-13 17:03:07 | Thanthirimale (Malwathu Oya) | 2.64 | 🟢 Normal | -0.040 |  |
| 2026-12-13 17:02:51 | Katharagama (Menik Ganga) | -0.05 | 🟢 Normal | 0.000 |  |
| 2026-12-13 17:02:36 | Hanwella (Kelani Ganga) | 1.95 | 🟢 Normal | -0.051 |  |
| 2026-12-13 17:02:20 | Glencourse (Kelani Ganga) | 9.78 | 🟢 Normal | -0.080 |  |
| 2026-12-13 17:02:14 | Thaldena (Mahaweli Ganga) | 1.02 | 🟢 Normal | 0.000 |  |
| 2026-12-13 17:02:12 | Norwood (Kelani Ganga) | 0.90 | 🟢 Normal | 0.000 |  |
| 2026-12-13 17:02:12 | Putupaula (Kalu Ganga) | 0.80 | 🟢 Normal | 0.032 | 🔺 Rising |
| 2026-12-13 17:02:08 | Siyambalanduwa (Heda Oya) | 1.21 | 🟢 Normal | -0.020 |  |
| 2026-12-13 17:02:03 | Moragaswewa (Deduru Oya) | 3.84 | 🟢 Normal | 0.063 | 🔺 Rising |
| 2026-12-13 17:01:47 | Wellawaya (Kirindi Oya) | 0.85 | 🟢 Normal | 0.000 |  |
| 2026-12-13 17:01:26 | Horowpothana (Yan Oya) | 2.32 | 🟢 Normal | 0.054 | 🔺 Rising |
| 2026-12-13 17:01:23 | Nakkala (Kumbukkan Oya) | 1.60 | 🟢 Normal | -0.021 |  |
| 2026-12-13 17:01:14 | Thanamalwila (Kirindi Oya) | 1.03 | 🟢 Normal | -0.010 |  |
| 2026-12-13 17:01:08 | Weraganthota (Mahaweli Ganga) | -0.48 | 🟢 Normal | -0.060 |  |
| 2026-12-13 17:00:39 | Pitabeddara (Nilwala Ganga) | 1.03 | 🟢 Normal | 0.000 |  |

## Latest by Station

*⌛ = Latest measurement is older than **24 hours**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-13 17:06:52 | Manampitiya (Mahaweli Ganga) | 4.55 | 🟠 Minor Flood | -0.073 |  |
| 2026-12-13 17:17:53 | Magura (Kalu Ganga) | 2.01 | 🟢 Normal | 0.380 | 🔺 Rising |
| 2026-12-13 17:05:45 | Nawalapitiya (Mahaweli Ganga) | 1.41 | 🟢 Normal | 0.240 | 🔺 Rising |
| 2026-12-13 17:06:47 | Kalawellawa (Millakanda) (Kalu Ganga) | 2.51 | 🟢 Normal | 0.125 | 🔺 Rising |
| 2026-12-13 17:07:32 | Rathnapura (Kalu Ganga) | 1.68 | 🟢 Normal | 0.098 | 🔺 Rising |
| 2026-12-13 17:03:18 | Kithulgala (Kelani Ganga) | 1.82 | 🟢 Normal | 0.071 | 🔺 Rising |
| 2026-12-13 17:02:03 | Moragaswewa (Deduru Oya) | 3.84 | 🟢 Normal | 0.063 | 🔺 Rising |
| 2026-12-13 17:01:26 | Horowpothana (Yan Oya) | 2.32 | 🟢 Normal | 0.054 | 🔺 Rising |
| 2026-12-13 17:09:28 | Peradeniya (Mahaweli Ganga) | 3.24 | 🟢 Normal | 0.040 | 🔺 Rising |
| 2026-12-13 17:02:12 | Putupaula (Kalu Ganga) | 0.80 | 🟢 Normal | 0.032 | 🔺 Rising |
| 2026-12-13 17:04:51 | Thalgahagoda (Nilwala Ganga) | 0.72 | 🟢 Normal | 0.031 | 🔺 Rising |
| 2026-12-13 17:04:45 | Galgamuwa (Mee Oya) | 1.08 | 🟢 Normal | 0.028 | 🔺 Rising |
| 2026-12-13 17:08:39 | Holombuwa (Kelani Ganga) | 0.73 | 🟢 Normal | 0.020 | 🔺 Rising |
| 2026-12-13 17:04:21 | Thawalama (Gin Ganga) | 1.60 | 🟢 Normal | 0.020 | 🔺 Rising |
| 2026-12-13 17:08:30 | Urawa (Nilwala Ganga) | 0.74 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-13 17:04:58 | Badalgama (Maha Oya) | 3.01 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-13 17:01:47 | Wellawaya (Kirindi Oya) | 0.85 | 🟢 Normal | 0.000 |  |
| 2026-12-13 17:04:31 | Yaka Wewa (Ma Oya) | 0.58 | 🟢 Normal | 0.000 |  |
| 2026-12-13 17:00:39 | Pitabeddara (Nilwala Ganga) | 1.03 | 🟢 Normal | 0.000 |  |
| 2026-12-13 17:02:12 | Norwood (Kelani Ganga) | 0.90 | 🟢 Normal | 0.000 |  |
| 2026-12-13 17:07:54 | Deraniyagala (Kelani Ganga) | 0.73 | 🟢 Normal | 0.000 |  |
| 2026-12-13 17:06:44 | Dunamale (Aththanagalu Oya) | 1.34 | 🟢 Normal | 0.000 |  |
| 2026-12-13 17:02:14 | Thaldena (Mahaweli Ganga) | 1.02 | 🟢 Normal | 0.000 |  |
| 2026-12-13 17:02:51 | Katharagama (Menik Ganga) | -0.05 | 🟢 Normal | 0.000 |  |
| 2026-12-13 17:03:26 | Kuda Oya (Kirindi Oya) | 1.54 | 🟢 Normal | 0.000 |  |
| 2026-12-13 17:05:53 | Moraketiya (Walawe Ganga) | 1.09 | 🟢 Normal | -0.010 |  |
| 2026-12-13 17:01:14 | Thanamalwila (Kirindi Oya) | 1.03 | 🟢 Normal | -0.010 |  |
| 2026-12-13 17:05:43 | Baddegama (Gin Ganga) | 1.32 | 🟢 Normal | -0.010 |  |
| 2026-12-13 17:02:08 | Siyambalanduwa (Heda Oya) | 1.21 | 🟢 Normal | -0.020 |  |
| 2026-12-13 17:03:16 | Giriulla (Maha Oya) | 1.75 | 🟢 Normal | -0.020 |  |
| 2026-12-13 17:01:23 | Nakkala (Kumbukkan Oya) | 1.60 | 🟢 Normal | -0.021 |  |
| 2026-12-13 17:06:41 | Panadugama (Nilwala Ganga) | 3.40 | 🟢 Normal | -0.029 |  |
| 2026-12-13 17:03:07 | Thanthirimale (Malwathu Oya) | 2.64 | 🟢 Normal | -0.040 |  |
| 2026-12-13 17:15:47 | Padiyathalawa (Maduru Oya) | 1.20 | 🟢 Normal | -0.041 |  |
| 2026-12-13 17:05:12 | Nagalagam Street (Kelani Ganga) | 0.56 | 🟢 Normal | -0.047 |  |
| 2026-12-13 17:03:56 | Ellagawa (Kalu Ganga) | 5.60 | 🟢 Normal | -0.048 |  |
| 2026-12-13 17:02:36 | Hanwella (Kelani Ganga) | 1.95 | 🟢 Normal | -0.051 |  |
| 2026-12-13 17:01:08 | Weraganthota (Mahaweli Ganga) | -0.48 | 🟢 Normal | -0.060 |  |
| 2026-12-13 17:02:20 | Glencourse (Kelani Ganga) | 9.78 | 🟢 Normal | -0.080 |  |

## River Water Level Charts by Station

### Manampitiya (Mahaweli Ganga)

![Manampitiya](images/stations/manampitiya.png)

### Magura (Kalu Ganga)

![Magura](images/stations/magura.png)

### Nawalapitiya (Mahaweli Ganga)

![Nawalapitiya](images/stations/nawalapitiya.png)

### Kalawellawa (Millakanda) (Kalu Ganga)

![Kalawellawa (Millakanda)](images/stations/kalawellawa-(millakanda).png)

### Rathnapura (Kalu Ganga)

![Rathnapura](images/stations/rathnapura.png)

### Kithulgala (Kelani Ganga)

![Kithulgala](images/stations/kithulgala.png)

### Moragaswewa (Deduru Oya)

![Moragaswewa](images/stations/moragaswewa.png)

### Horowpothana (Yan Oya)

![Horowpothana](images/stations/horowpothana.png)

### Peradeniya (Mahaweli Ganga)

![Peradeniya](images/stations/peradeniya.png)

### Putupaula (Kalu Ganga)

![Putupaula](images/stations/putupaula.png)

### Thalgahagoda (Nilwala Ganga)

![Thalgahagoda](images/stations/thalgahagoda.png)

### Galgamuwa (Mee Oya)

![Galgamuwa](images/stations/galgamuwa.png)

### Holombuwa (Kelani Ganga)

![Holombuwa](images/stations/holombuwa.png)

### Thawalama (Gin Ganga)

![Thawalama](images/stations/thawalama.png)

### Urawa (Nilwala Ganga)

![Urawa](images/stations/urawa.png)

### Badalgama (Maha Oya)

![Badalgama](images/stations/badalgama.png)

### Wellawaya (Kirindi Oya)

![Wellawaya](images/stations/wellawaya.png)

### Yaka Wewa (Ma Oya)

![Yaka Wewa](images/stations/yaka-wewa.png)

### Pitabeddara (Nilwala Ganga)

![Pitabeddara](images/stations/pitabeddara.png)

### Norwood (Kelani Ganga)

![Norwood](images/stations/norwood.png)

### Deraniyagala (Kelani Ganga)

![Deraniyagala](images/stations/deraniyagala.png)

### Dunamale (Aththanagalu Oya)

![Dunamale](images/stations/dunamale.png)

### Thaldena (Mahaweli Ganga)

![Thaldena](images/stations/thaldena.png)

### Katharagama (Menik Ganga)

![Katharagama](images/stations/katharagama.png)

### Kuda Oya (Kirindi Oya)

![Kuda Oya](images/stations/kuda-oya.png)

### Moraketiya (Walawe Ganga)

![Moraketiya](images/stations/moraketiya.png)

### Thanamalwila (Kirindi Oya)

![Thanamalwila](images/stations/thanamalwila.png)

### Baddegama (Gin Ganga)

![Baddegama](images/stations/baddegama.png)

### Siyambalanduwa (Heda Oya)

![Siyambalanduwa](images/stations/siyambalanduwa.png)

### Giriulla (Maha Oya)

![Giriulla](images/stations/giriulla.png)

### Nakkala (Kumbukkan Oya)

![Nakkala](images/stations/nakkala.png)

### Panadugama (Nilwala Ganga)

![Panadugama](images/stations/panadugama.png)

### Thanthirimale (Malwathu Oya)

![Thanthirimale](images/stations/thanthirimale.png)

### Padiyathalawa (Maduru Oya)

![Padiyathalawa](images/stations/padiyathalawa.png)

### Nagalagam Street (Kelani Ganga)

![Nagalagam Street](images/stations/nagalagam-street.png)

### Ellagawa (Kalu Ganga)

![Ellagawa](images/stations/ellagawa.png)

### Hanwella (Kelani Ganga)

![Hanwella](images/stations/hanwella.png)

### Weraganthota (Mahaweli Ganga)

![Weraganthota](images/stations/weraganthota.png)

### Glencourse (Kelani Ganga)

![Glencourse](images/stations/glencourse.png)

![Maintainer](https://img.shields.io/badge/maintainer-nuuuwan-red)
![MadeWith](https://img.shields.io/badge/made_with-python-blue)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)