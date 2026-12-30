# lk_irrigation 🇱🇰

![Status: Live](https://img.shields.io/badge/status-live-brightgreen)
![LastUpdated](https://img.shields.io/badge/last_updated-2026--12--30_09:03:32-green)

Realtime Data about *River Water Levels* in Sri Lanka, from the [Irrigation Deptartment](https://www.irrigation.gov.lk)'s [Hydrology and Disaster Management](https://www.irrigation.gov.lk/web/index.php?option=com_content&view=article&id=27&Itemid=128&lang=en) Division.

- [Complete Dataset](data/rwlds) with **356,483 measurements** from **39** stations.
- [Scrape and load logic](src/lk_irrigation/rwld/RiverWaterLevelDataLoadMixin.py)
- [Original Data source](https://www.arcgis.com/apps/dashboards/2cffe83c9ff5497d97375498bdf3ff38)

🇱🇰 River water alerts: 🟡 Moraketiya — Alert
Source: Sri Lanka Irrigation Department https://www.irrigation.gov.lk
Repo: https://github.com/nuuuwan/lk_irrigation
## River Water Level Map

![River Water Level Map](images/map.png)

## Latest measurements

*There were **25** measurements in the last **1 hour**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-30 09:03:32 | Kalawellawa (Millakanda) (Kalu Ganga) | 2.52 | 🟢 Normal | 0.000 |  |
| 2026-12-30 09:03:19 | Giriulla (Maha Oya) | 2.23 | 🟢 Normal | 0.051 | 🔺 Rising |
| 2026-12-30 09:03:14 | Moraketiya (Walawe Ganga) | 3.15 | 🟡 Alert | 0.010 | 🔺 Rising |
| 2026-12-30 09:03:14 | Weraganthota (Mahaweli Ganga) | 0.73 | 🟢 Normal | 0.260 | 🔺 Rising |
| 2026-12-30 09:03:07 | Panadugama (Nilwala Ganga) | 3.38 | 🟢 Normal | -0.024 |  |
| 2026-12-30 09:03:06 | Hanwella (Kelani Ganga) | 2.12 | 🟢 Normal | -0.040 |  |
| 2026-12-30 09:02:53 | Kithulgala (Kelani Ganga) | 1.60 | 🟢 Normal | -0.051 |  |
| 2026-12-30 09:02:38 | Siyambalanduwa (Heda Oya) | 2.37 | 🟢 Normal | -0.134 |  |
| 2026-12-30 09:02:37 | Deraniyagala (Kelani Ganga) | 0.57 | 🟢 Normal | 0.020 | 🔺 Rising |
| 2026-12-30 09:02:22 | Horowpothana (Yan Oya) | 2.74 | 🟢 Normal | 0.058 | 🔺 Rising |
| 2026-12-30 09:02:18 | Wellawaya (Kirindi Oya) | 1.79 | 🟢 Normal | -0.020 |  |
| 2026-12-30 09:02:10 | Katharagama (Menik Ganga) | 0.39 | 🟢 Normal | 0.060 | 🔺 Rising |
| 2026-12-30 09:02:09 | Nawalapitiya (Mahaweli Ganga) | 1.27 | 🟢 Normal | -0.049 |  |
| 2026-12-30 09:02:04 | Thawalama (Gin Ganga) | 1.65 | 🟢 Normal | 0.000 |  |
| 2026-12-30 09:01:55 | Nakkala (Kumbukkan Oya) | 2.24 | 🟢 Normal | -0.059 |  |
| 2026-12-30 09:01:48 | Kuda Oya (Kirindi Oya) | 2.45 | 🟢 Normal | -0.248 |  |
| 2026-12-30 09:01:44 | Thalgahagoda (Nilwala Ganga) | 0.69 | 🟢 Normal | 0.000 |  |
| 2026-12-30 09:01:40 | Ellagawa (Kalu Ganga) | 5.02 | 🟢 Normal | 0.000 |  |
| 2026-12-30 09:01:32 | Nagalagam Street (Kelani Ganga) | 0.40 | 🟢 Normal | -0.094 |  |
| 2026-12-30 09:01:31 | Thanamalwila (Kirindi Oya) | 2.80 | 🟢 Normal | -0.149 |  |
| 2026-12-30 09:01:12 | Peradeniya (Mahaweli Ganga) | 2.61 | 🟢 Normal | -0.126 |  |
| 2026-12-30 09:00:53 | Thaldena (Mahaweli Ganga) | 1.56 | 🟢 Normal | -0.053 |  |
| 2026-12-30 09:00:45 | Putupaula (Kalu Ganga) | 0.68 | 🟢 Normal | -0.074 |  |
| 2026-12-30 09:00:40 | Yaka Wewa (Ma Oya) | 0.64 | 🟢 Normal | 0.000 |  |
| 2026-12-30 08:36:49 | Urawa (Nilwala Ganga) | 0.60 | 🟢 Normal | 0.000 |  |

## Latest by Station

*⌛ = Latest measurement is older than **24 hours**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-30 09:03:14 | Moraketiya (Walawe Ganga) | 3.15 | 🟡 Alert | 0.010 | 🔺 Rising |
| 2026-12-30 08:01:12 | Manampitiya (Mahaweli Ganga) | 2.76 | 🟢 Normal | 0.510 | 🔺 Rising |
| 2026-12-30 08:02:48 | Rathnapura (Kalu Ganga) | 2.47 | 🟢 Normal | 0.275 | 🔺 Rising |
| 2026-12-30 09:03:14 | Weraganthota (Mahaweli Ganga) | 0.73 | 🟢 Normal | 0.260 | 🔺 Rising |
| 2026-12-30 09:02:10 | Katharagama (Menik Ganga) | 0.39 | 🟢 Normal | 0.060 | 🔺 Rising |
| 2026-12-30 09:02:22 | Horowpothana (Yan Oya) | 2.74 | 🟢 Normal | 0.058 | 🔺 Rising |
| 2026-12-30 09:03:19 | Giriulla (Maha Oya) | 2.23 | 🟢 Normal | 0.051 | 🔺 Rising |
| 2026-12-30 09:02:37 | Deraniyagala (Kelani Ganga) | 0.57 | 🟢 Normal | 0.020 | 🔺 Rising |
| 2026-12-30 08:01:19 | Thanthirimale (Malwathu Oya) | 1.65 | 🟢 Normal | 0.011 | 🔺 Rising |
| 2026-12-30 08:03:11 | Moragaswewa (Deduru Oya) | 0.99 | 🟢 Normal | 0.011 | 🔺 Rising |
| 2026-12-30 09:00:40 | Yaka Wewa (Ma Oya) | 0.64 | 🟢 Normal | 0.000 |  |
| 2026-12-30 08:07:45 | Galgamuwa (Mee Oya) | 0.72 | 🟢 Normal | 0.000 |  |
| 2026-12-30 08:05:11 | Pitabeddara (Nilwala Ganga) | 0.78 | 🟢 Normal | 0.000 |  |
| 2026-12-30 08:05:20 | Norwood (Kelani Ganga) | 0.89 | 🟢 Normal | 0.000 |  |
| 2026-12-30 09:01:40 | Ellagawa (Kalu Ganga) | 5.02 | 🟢 Normal | 0.000 |  |
| 2026-12-30 08:06:17 | Baddegama (Gin Ganga) | 1.54 | 🟢 Normal | 0.000 |  |
| 2026-12-30 08:01:20 | Padiyathalawa (Maduru Oya) | 1.15 | 🟢 Normal | 0.000 |  |
| 2026-12-30 08:03:48 | Badalgama (Maha Oya) | 2.20 | 🟢 Normal | 0.000 |  |
| 2026-12-30 08:03:44 | Holombuwa (Kelani Ganga) | 0.70 | 🟢 Normal | 0.000 |  |
| 2026-12-30 09:02:04 | Thawalama (Gin Ganga) | 1.65 | 🟢 Normal | 0.000 |  |
| 2026-12-30 08:36:49 | Urawa (Nilwala Ganga) | 0.60 | 🟢 Normal | 0.000 |  |
| 2026-12-30 09:01:44 | Thalgahagoda (Nilwala Ganga) | 0.69 | 🟢 Normal | 0.000 |  |
| 2026-12-30 09:03:32 | Kalawellawa (Millakanda) (Kalu Ganga) | 2.52 | 🟢 Normal | 0.000 |  |
| 2026-12-30 09:02:18 | Wellawaya (Kirindi Oya) | 1.79 | 🟢 Normal | -0.020 |  |
| 2026-12-30 09:03:07 | Panadugama (Nilwala Ganga) | 3.38 | 🟢 Normal | -0.024 |  |
| 2026-12-30 08:07:09 | Glencourse (Kelani Ganga) | 10.41 | 🟢 Normal | -0.038 |  |
| 2026-12-30 09:03:06 | Hanwella (Kelani Ganga) | 2.12 | 🟢 Normal | -0.040 |  |
| 2026-12-30 09:02:09 | Nawalapitiya (Mahaweli Ganga) | 1.27 | 🟢 Normal | -0.049 |  |
| 2026-12-30 09:02:53 | Kithulgala (Kelani Ganga) | 1.60 | 🟢 Normal | -0.051 |  |
| 2026-12-30 09:00:53 | Thaldena (Mahaweli Ganga) | 1.56 | 🟢 Normal | -0.053 |  |
| 2026-12-30 08:00:08 | Magura (Kalu Ganga) | 1.80 | 🟢 Normal | -0.053 |  |
| 2026-12-30 09:01:55 | Nakkala (Kumbukkan Oya) | 2.24 | 🟢 Normal | -0.059 |  |
| 2026-12-30 08:01:50 | Dunamale (Aththanagalu Oya) | 1.69 | 🟢 Normal | -0.064 |  |
| 2026-12-30 09:00:45 | Putupaula (Kalu Ganga) | 0.68 | 🟢 Normal | -0.074 |  |
| 2026-12-30 09:01:32 | Nagalagam Street (Kelani Ganga) | 0.40 | 🟢 Normal | -0.094 |  |
| 2026-12-30 09:01:12 | Peradeniya (Mahaweli Ganga) | 2.61 | 🟢 Normal | -0.126 |  |
| 2026-12-30 09:02:38 | Siyambalanduwa (Heda Oya) | 2.37 | 🟢 Normal | -0.134 |  |
| 2026-12-30 09:01:31 | Thanamalwila (Kirindi Oya) | 2.80 | 🟢 Normal | -0.149 |  |
| 2026-12-30 09:01:48 | Kuda Oya (Kirindi Oya) | 2.45 | 🟢 Normal | -0.248 |  |

## River Water Level Charts by Station

### Moraketiya (Walawe Ganga)

![Moraketiya](images/stations/moraketiya.png)

### Manampitiya (Mahaweli Ganga)

![Manampitiya](images/stations/manampitiya.png)

### Rathnapura (Kalu Ganga)

![Rathnapura](images/stations/rathnapura.png)

### Weraganthota (Mahaweli Ganga)

![Weraganthota](images/stations/weraganthota.png)

### Katharagama (Menik Ganga)

![Katharagama](images/stations/katharagama.png)

### Horowpothana (Yan Oya)

![Horowpothana](images/stations/horowpothana.png)

### Giriulla (Maha Oya)

![Giriulla](images/stations/giriulla.png)

### Deraniyagala (Kelani Ganga)

![Deraniyagala](images/stations/deraniyagala.png)

### Thanthirimale (Malwathu Oya)

![Thanthirimale](images/stations/thanthirimale.png)

### Moragaswewa (Deduru Oya)

![Moragaswewa](images/stations/moragaswewa.png)

### Yaka Wewa (Ma Oya)

![Yaka Wewa](images/stations/yaka-wewa.png)

### Galgamuwa (Mee Oya)

![Galgamuwa](images/stations/galgamuwa.png)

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

### Badalgama (Maha Oya)

![Badalgama](images/stations/badalgama.png)

### Holombuwa (Kelani Ganga)

![Holombuwa](images/stations/holombuwa.png)

### Thawalama (Gin Ganga)

![Thawalama](images/stations/thawalama.png)

### Urawa (Nilwala Ganga)

![Urawa](images/stations/urawa.png)

### Thalgahagoda (Nilwala Ganga)

![Thalgahagoda](images/stations/thalgahagoda.png)

### Kalawellawa (Millakanda) (Kalu Ganga)

![Kalawellawa (Millakanda)](images/stations/kalawellawa-(millakanda).png)

### Wellawaya (Kirindi Oya)

![Wellawaya](images/stations/wellawaya.png)

### Panadugama (Nilwala Ganga)

![Panadugama](images/stations/panadugama.png)

### Glencourse (Kelani Ganga)

![Glencourse](images/stations/glencourse.png)

### Hanwella (Kelani Ganga)

![Hanwella](images/stations/hanwella.png)

### Nawalapitiya (Mahaweli Ganga)

![Nawalapitiya](images/stations/nawalapitiya.png)

### Kithulgala (Kelani Ganga)

![Kithulgala](images/stations/kithulgala.png)

### Thaldena (Mahaweli Ganga)

![Thaldena](images/stations/thaldena.png)

### Magura (Kalu Ganga)

![Magura](images/stations/magura.png)

### Nakkala (Kumbukkan Oya)

![Nakkala](images/stations/nakkala.png)

### Dunamale (Aththanagalu Oya)

![Dunamale](images/stations/dunamale.png)

### Putupaula (Kalu Ganga)

![Putupaula](images/stations/putupaula.png)

### Nagalagam Street (Kelani Ganga)

![Nagalagam Street](images/stations/nagalagam-street.png)

### Peradeniya (Mahaweli Ganga)

![Peradeniya](images/stations/peradeniya.png)

### Siyambalanduwa (Heda Oya)

![Siyambalanduwa](images/stations/siyambalanduwa.png)

### Thanamalwila (Kirindi Oya)

![Thanamalwila](images/stations/thanamalwila.png)

### Kuda Oya (Kirindi Oya)

![Kuda Oya](images/stations/kuda-oya.png)

![Maintainer](https://img.shields.io/badge/maintainer-nuuuwan-red)
![MadeWith](https://img.shields.io/badge/made_with-python-blue)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)