# lk_irrigation 🇱🇰

![Status: Live](https://img.shields.io/badge/status-live-brightgreen)
![LastUpdated](https://img.shields.io/badge/last_updated-2026--12--13_13:19:55-green)

Realtime Data about *River Water Levels* in Sri Lanka, from the [Irrigation Deptartment](https://www.irrigation.gov.lk)'s [Hydrology and Disaster Management](https://www.irrigation.gov.lk/web/index.php?option=com_content&view=article&id=27&Itemid=128&lang=en) Division.

- [Complete Dataset](data/rwlds) with **341,424 measurements** from **39** stations.
- [Scrape and load logic](src/lk_irrigation/rwld/RiverWaterLevelDataLoadMixin.py)
- [Original Data source](https://www.arcgis.com/apps/dashboards/2cffe83c9ff5497d97375498bdf3ff38)

🇱🇰 River water alerts: 🟠 Manampitiya — Minor Flood
Source: Sri Lanka Irrigation Department https://www.irrigation.gov.lk
Repo: https://github.com/nuuuwan/lk_irrigation
## River Water Level Map

![River Water Level Map](images/map.png)

## Latest measurements

*There were **21** measurements in the last **1 hour**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-13 13:19:55 | Magura (Kalu Ganga) | 1.70 | 🟢 Normal | -0.034 |  |
| 2026-12-13 13:16:11 | Putupaula (Kalu Ganga) | 0.50 | 🟢 Normal | -0.065 |  |
| 2026-12-13 13:15:14 | Baddegama (Gin Ganga) | 1.36 | 🟢 Normal | -0.018 |  |
| 2026-12-13 13:10:32 | Panadugama (Nilwala Ganga) | 3.51 | 🟢 Normal | -0.018 |  |
| 2026-12-13 13:08:50 | Kalawellawa (Millakanda) (Kalu Ganga) | 2.42 | 🟢 Normal | -0.047 |  |
| 2026-12-13 13:08:00 | Katharagama (Menik Ganga) | -0.04 | 🟢 Normal | -0.009 |  |
| 2026-12-13 13:06:04 | Peradeniya (Mahaweli Ganga) | 3.25 | 🟢 Normal | -0.084 |  |
| 2026-12-13 13:05:51 | Glencourse (Kelani Ganga) | 10.03 | 🟢 Normal | -0.049 |  |
| 2026-12-13 13:05:38 | Badalgama (Maha Oya) | 2.99 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-13 13:05:38 | Nagalagam Street (Kelani Ganga) | 0.43 | 🟢 Normal | 0.061 | 🔺 Rising |
| 2026-12-13 13:05:38 | Rathnapura (Kalu Ganga) | 1.50 | 🟢 Normal | -0.060 |  |
| 2026-12-13 13:05:33 | Holombuwa (Kelani Ganga) | 0.69 | 🟢 Normal | -0.020 |  |
| 2026-12-13 13:04:31 | Thaldena (Mahaweli Ganga) | 1.02 | 🟢 Normal | -0.010 |  |
| 2026-12-13 13:04:12 | Kuda Oya (Kirindi Oya) | 1.54 | 🟢 Normal | 0.000 |  |
| 2026-12-13 13:03:37 | Norwood (Kelani Ganga) | 0.87 | 🟢 Normal | -0.020 |  |
| 2026-12-13 13:03:20 | Urawa (Nilwala Ganga) | 0.73 | 🟢 Normal | -0.010 |  |
| 2026-12-13 13:03:19 | Pitabeddara (Nilwala Ganga) | 1.03 | 🟢 Normal | 0.000 |  |
| 2026-12-13 13:03:05 | Deraniyagala (Kelani Ganga) | 0.51 | 🟢 Normal | -0.020 |  |
| 2026-12-13 13:03:04 | Thawalama (Gin Ganga) | 1.60 | 🟢 Normal | -0.020 |  |
| 2026-12-13 13:02:59 | Hanwella (Kelani Ganga) | 2.20 | 🟢 Normal | -0.080 |  |
| 2026-12-13 13:02:28 | Siyambalanduwa (Heda Oya) | 1.27 | 🟢 Normal | -0.050 |  |

## Latest by Station

*⌛ = Latest measurement is older than **24 hours**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-13 13:00:49 | Manampitiya (Mahaweli Ganga) | 4.86 | 🟠 Minor Flood | -0.021 |  |
| 2026-12-13 13:02:05 | Moragaswewa (Deduru Oya) | 3.51 | 🟢 Normal | 0.186 | 🔺 Rising |
| 2026-12-13 13:05:38 | Nagalagam Street (Kelani Ganga) | 0.43 | 🟢 Normal | 0.061 | 🔺 Rising |
| 2026-12-13 13:00:32 | Weraganthota (Mahaweli Ganga) | -0.30 | 🟢 Normal | 0.040 | 🔺 Rising |
| 2026-12-13 13:02:04 | Kithulgala (Kelani Ganga) | 1.48 | 🟢 Normal | 0.020 | 🔺 Rising |
| 2026-12-13 13:05:38 | Badalgama (Maha Oya) | 2.99 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-13 13:01:11 | Yaka Wewa (Ma Oya) | 0.58 | 🟢 Normal | 0.000 |  |
| 2026-12-13 13:02:11 | Horowpothana (Yan Oya) | 2.20 | 🟢 Normal | 0.000 |  |
| 2026-12-13 13:01:45 | Galgamuwa (Mee Oya) | 0.85 | 🟢 Normal | 0.000 |  |
| 2026-12-13 13:03:19 | Pitabeddara (Nilwala Ganga) | 1.03 | 🟢 Normal | 0.000 |  |
| 2026-12-13 13:01:51 | Moraketiya (Walawe Ganga) | 1.70 | 🟢 Normal | 0.000 |  |
| 2026-12-13 13:00:56 | Dunamale (Aththanagalu Oya) | 1.32 | 🟢 Normal | 0.000 |  |
| 2026-12-13 13:04:12 | Kuda Oya (Kirindi Oya) | 1.54 | 🟢 Normal | 0.000 |  |
| 2026-12-13 13:08:00 | Katharagama (Menik Ganga) | -0.04 | 🟢 Normal | -0.009 |  |
| 2026-12-13 13:04:31 | Thaldena (Mahaweli Ganga) | 1.02 | 🟢 Normal | -0.010 |  |
| 2026-12-13 13:00:21 | Wellawaya (Kirindi Oya) | 1.04 | 🟢 Normal | -0.010 |  |
| 2026-12-13 13:01:49 | Giriulla (Maha Oya) | 1.80 | 🟢 Normal | -0.010 |  |
| 2026-12-13 13:01:32 | Thanamalwila (Kirindi Oya) | 1.11 | 🟢 Normal | -0.010 |  |
| 2026-12-13 13:03:20 | Urawa (Nilwala Ganga) | 0.73 | 🟢 Normal | -0.010 |  |
| 2026-12-13 13:01:02 | Nawalapitiya (Mahaweli Ganga) | 1.23 | 🟢 Normal | -0.011 |  |
| 2026-12-13 13:01:10 | Nakkala (Kumbukkan Oya) | 1.68 | 🟢 Normal | -0.011 |  |
| 2026-12-13 13:10:32 | Panadugama (Nilwala Ganga) | 3.51 | 🟢 Normal | -0.018 |  |
| 2026-12-13 13:15:14 | Baddegama (Gin Ganga) | 1.36 | 🟢 Normal | -0.018 |  |
| 2026-12-13 13:03:04 | Thawalama (Gin Ganga) | 1.60 | 🟢 Normal | -0.020 |  |
| 2026-12-13 13:03:37 | Norwood (Kelani Ganga) | 0.87 | 🟢 Normal | -0.020 |  |
| 2026-12-13 13:03:05 | Deraniyagala (Kelani Ganga) | 0.51 | 🟢 Normal | -0.020 |  |
| 2026-12-13 13:05:33 | Holombuwa (Kelani Ganga) | 0.69 | 🟢 Normal | -0.020 |  |
| 2026-12-13 12:01:52 | Thanthirimale (Malwathu Oya) | 2.92 | 🟢 Normal | -0.030 |  |
| 2026-12-13 13:00:13 | Thalgahagoda (Nilwala Ganga) | 0.73 | 🟢 Normal | -0.030 |  |
| 2026-12-13 13:19:55 | Magura (Kalu Ganga) | 1.70 | 🟢 Normal | -0.034 |  |
| 2026-12-13 13:08:50 | Kalawellawa (Millakanda) (Kalu Ganga) | 2.42 | 🟢 Normal | -0.047 |  |
| 2026-12-13 13:05:51 | Glencourse (Kelani Ganga) | 10.03 | 🟢 Normal | -0.049 |  |
| 2026-12-13 13:02:28 | Siyambalanduwa (Heda Oya) | 1.27 | 🟢 Normal | -0.050 |  |
| 2026-12-13 13:00:43 | Padiyathalawa (Maduru Oya) | 1.35 | 🟢 Normal | -0.050 |  |
| 2026-12-13 13:05:38 | Rathnapura (Kalu Ganga) | 1.50 | 🟢 Normal | -0.060 |  |
| 2026-12-13 13:16:11 | Putupaula (Kalu Ganga) | 0.50 | 🟢 Normal | -0.065 |  |
| 2026-12-13 13:01:40 | Ellagawa (Kalu Ganga) | 5.62 | 🟢 Normal | -0.074 |  |
| 2026-12-13 13:02:59 | Hanwella (Kelani Ganga) | 2.20 | 🟢 Normal | -0.080 |  |
| 2026-12-13 13:06:04 | Peradeniya (Mahaweli Ganga) | 3.25 | 🟢 Normal | -0.084 |  |

## River Water Level Charts by Station

### Manampitiya (Mahaweli Ganga)

![Manampitiya](images/stations/manampitiya.png)

### Moragaswewa (Deduru Oya)

![Moragaswewa](images/stations/moragaswewa.png)

### Nagalagam Street (Kelani Ganga)

![Nagalagam Street](images/stations/nagalagam-street.png)

### Weraganthota (Mahaweli Ganga)

![Weraganthota](images/stations/weraganthota.png)

### Kithulgala (Kelani Ganga)

![Kithulgala](images/stations/kithulgala.png)

### Badalgama (Maha Oya)

![Badalgama](images/stations/badalgama.png)

### Yaka Wewa (Ma Oya)

![Yaka Wewa](images/stations/yaka-wewa.png)

### Horowpothana (Yan Oya)

![Horowpothana](images/stations/horowpothana.png)

### Galgamuwa (Mee Oya)

![Galgamuwa](images/stations/galgamuwa.png)

### Pitabeddara (Nilwala Ganga)

![Pitabeddara](images/stations/pitabeddara.png)

### Moraketiya (Walawe Ganga)

![Moraketiya](images/stations/moraketiya.png)

### Dunamale (Aththanagalu Oya)

![Dunamale](images/stations/dunamale.png)

### Kuda Oya (Kirindi Oya)

![Kuda Oya](images/stations/kuda-oya.png)

### Katharagama (Menik Ganga)

![Katharagama](images/stations/katharagama.png)

### Thaldena (Mahaweli Ganga)

![Thaldena](images/stations/thaldena.png)

### Wellawaya (Kirindi Oya)

![Wellawaya](images/stations/wellawaya.png)

### Giriulla (Maha Oya)

![Giriulla](images/stations/giriulla.png)

### Thanamalwila (Kirindi Oya)

![Thanamalwila](images/stations/thanamalwila.png)

### Urawa (Nilwala Ganga)

![Urawa](images/stations/urawa.png)

### Nawalapitiya (Mahaweli Ganga)

![Nawalapitiya](images/stations/nawalapitiya.png)

### Nakkala (Kumbukkan Oya)

![Nakkala](images/stations/nakkala.png)

### Panadugama (Nilwala Ganga)

![Panadugama](images/stations/panadugama.png)

### Baddegama (Gin Ganga)

![Baddegama](images/stations/baddegama.png)

### Thawalama (Gin Ganga)

![Thawalama](images/stations/thawalama.png)

### Norwood (Kelani Ganga)

![Norwood](images/stations/norwood.png)

### Deraniyagala (Kelani Ganga)

![Deraniyagala](images/stations/deraniyagala.png)

### Holombuwa (Kelani Ganga)

![Holombuwa](images/stations/holombuwa.png)

### Thanthirimale (Malwathu Oya)

![Thanthirimale](images/stations/thanthirimale.png)

### Thalgahagoda (Nilwala Ganga)

![Thalgahagoda](images/stations/thalgahagoda.png)

### Magura (Kalu Ganga)

![Magura](images/stations/magura.png)

### Kalawellawa (Millakanda) (Kalu Ganga)

![Kalawellawa (Millakanda)](images/stations/kalawellawa-(millakanda).png)

### Glencourse (Kelani Ganga)

![Glencourse](images/stations/glencourse.png)

### Siyambalanduwa (Heda Oya)

![Siyambalanduwa](images/stations/siyambalanduwa.png)

### Padiyathalawa (Maduru Oya)

![Padiyathalawa](images/stations/padiyathalawa.png)

### Rathnapura (Kalu Ganga)

![Rathnapura](images/stations/rathnapura.png)

### Putupaula (Kalu Ganga)

![Putupaula](images/stations/putupaula.png)

### Ellagawa (Kalu Ganga)

![Ellagawa](images/stations/ellagawa.png)

### Hanwella (Kelani Ganga)

![Hanwella](images/stations/hanwella.png)

### Peradeniya (Mahaweli Ganga)

![Peradeniya](images/stations/peradeniya.png)

![Maintainer](https://img.shields.io/badge/maintainer-nuuuwan-red)
![MadeWith](https://img.shields.io/badge/made_with-python-blue)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)