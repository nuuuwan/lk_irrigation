# lk_irrigation 🇱🇰

![Status: Live](https://img.shields.io/badge/status-live-brightgreen)
![LastUpdated](https://img.shields.io/badge/last_updated-2027--01--01_12:21:40-green)

Realtime Data about *River Water Levels* in Sri Lanka, from the [Irrigation Deptartment](https://www.irrigation.gov.lk)'s [Hydrology and Disaster Management](https://www.irrigation.gov.lk/web/index.php?option=com_content&view=article&id=27&Itemid=128&lang=en) Division.

- [Complete Dataset](data/rwlds) with **358,423 measurements** from **39** stations.
- [Scrape and load logic](src/lk_irrigation/rwld/RiverWaterLevelDataLoadMixin.py)
- [Original Data source](https://www.arcgis.com/apps/dashboards/2cffe83c9ff5497d97375498bdf3ff38)

🇱🇰 River water alerts: No active alerts.
Source: Sri Lanka Irrigation Department https://www.irrigation.gov.lk
Repo: https://github.com/nuuuwan/lk_irrigation
## River Water Level Map

![River Water Level Map](images/map.png)

## Latest measurements

*There were **38** measurements in the last **1 hour**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2027-01-01 12:21:40 | Thanthirimale (Malwathu Oya) | 1.24 | 🟢 Normal | 0.000 |  |
| 2027-01-01 12:11:35 | Pitabeddara (Nilwala Ganga) | 0.76 | 🟢 Normal | 0.019 | 🔺 Rising |
| 2027-01-01 12:11:13 | Panadugama (Nilwala Ganga) | 2.98 | 🟢 Normal | 0.000 |  |
| 2027-01-01 12:08:45 | Kithulgala (Kelani Ganga) | 1.43 | 🟢 Normal | 0.128 | 🔺 Rising |
| 2027-01-01 12:06:49 | Thalgahagoda (Nilwala Ganga) | 0.39 | 🟢 Normal | -0.010 |  |
| 2027-01-01 12:06:31 | Nagalagam Street (Kelani Ganga) | 0.21 | 🟢 Normal | -0.028 |  |
| 2027-01-01 12:06:13 | Norwood (Kelani Ganga) | 0.71 | 🟢 Normal | 0.000 |  |
| 2027-01-01 12:06:10 | Rathnapura (Kalu Ganga) | 1.20 | 🟢 Normal | -0.038 |  |
| 2027-01-01 12:05:59 | Badalgama (Maha Oya) | 2.21 | 🟢 Normal | 0.000 |  |
| 2027-01-01 12:05:13 | Magura (Kalu Ganga) | 1.47 | 🟢 Normal | 0.000 |  |
| 2027-01-01 12:04:55 | Padiyathalawa (Maduru Oya) | 1.45 | 🟢 Normal | 0.028 | 🔺 Rising |
| 2027-01-01 12:04:49 | Yaka Wewa (Ma Oya) | 0.59 | 🟢 Normal | 0.000 |  |
| 2027-01-01 12:04:41 | Thanamalwila (Kirindi Oya) | 1.46 | 🟢 Normal | 0.000 |  |
| 2027-01-01 12:04:27 | Horowpothana (Yan Oya) | 2.49 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2027-01-01 12:04:26 | Holombuwa (Kelani Ganga) | 0.42 | 🟢 Normal | 0.000 |  |
| 2027-01-01 12:03:49 | Katharagama (Menik Ganga) | 0.33 | 🟢 Normal | 0.000 |  |
| 2027-01-01 12:03:47 | Dunamale (Aththanagalu Oya) | 1.86 | 🟢 Normal | -0.010 |  |
| 2027-01-01 12:03:27 | Moragaswewa (Deduru Oya) | 0.47 | 🟢 Normal | 0.000 |  |
| 2027-01-01 12:03:22 | Thaldena (Mahaweli Ganga) | 1.22 | 🟢 Normal | -0.021 |  |
| 2027-01-01 12:03:14 | Thawalama (Gin Ganga) | 1.55 | 🟢 Normal | -0.040 |  |
| 2027-01-01 12:03:12 | Deraniyagala (Kelani Ganga) | 0.41 | 🟢 Normal | 0.000 |  |
| 2027-01-01 12:02:50 | Glencourse (Kelani Ganga) | 8.99 | 🟢 Normal | -0.010 |  |
| 2027-01-01 12:02:32 | Siyambalanduwa (Heda Oya) | 1.29 | 🟢 Normal | -0.010 |  |
| 2027-01-01 12:02:28 | Galgamuwa (Mee Oya) | 0.33 | 🟢 Normal | -0.010 |  |
| 2027-01-01 12:02:25 | Moraketiya (Walawe Ganga) | 1.30 | 🟢 Normal | -0.594 |  |
| 2027-01-01 12:02:21 | Giriulla (Maha Oya) | 1.09 | 🟢 Normal | -0.010 |  |
| 2027-01-01 12:02:21 | Wellawaya (Kirindi Oya) | 1.36 | 🟢 Normal | -0.023 |  |
| 2027-01-01 12:02:14 | Hanwella (Kelani Ganga) | 0.84 | 🟢 Normal | -0.021 |  |
| 2027-01-01 12:02:13 | Kuda Oya (Kirindi Oya) | 1.48 | 🟢 Normal | -0.010 |  |
| 2027-01-01 12:02:09 | Kalawellawa (Millakanda) (Kalu Ganga) | 2.14 | 🟢 Normal | -0.030 |  |
| 2027-01-01 12:02:08 | Peradeniya (Mahaweli Ganga) | 1.60 | 🟢 Normal | 0.000 |  |
| 2027-01-01 12:02:03 | Baddegama (Gin Ganga) | 1.76 | 🟢 Normal | -0.023 |  |
| 2027-01-01 12:02:01 | Putupaula (Kalu Ganga) | 0.40 | 🟢 Normal | -0.087 |  |
| 2027-01-01 12:01:54 | Weraganthota (Mahaweli Ganga) | -0.18 | 🟢 Normal | 0.111 | 🔺 Rising |
| 2027-01-01 12:01:39 | Ellagawa (Kalu Ganga) | 4.67 | 🟢 Normal | -0.010 |  |
| 2027-01-01 12:01:27 | Manampitiya (Mahaweli Ganga) | 2.60 | 🟢 Normal | 0.000 |  |
| 2027-01-01 12:00:54 | Nakkala (Kumbukkan Oya) | 1.94 | 🟢 Normal | -0.079 |  |
| 2027-01-01 12:00:51 | Nawalapitiya (Mahaweli Ganga) | 0.95 | 🟢 Normal | -0.010 |  |

## Latest by Station

*⌛ = Latest measurement is older than **24 hours**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2027-01-01 12:08:45 | Kithulgala (Kelani Ganga) | 1.43 | 🟢 Normal | 0.128 | 🔺 Rising |
| 2027-01-01 12:01:54 | Weraganthota (Mahaweli Ganga) | -0.18 | 🟢 Normal | 0.111 | 🔺 Rising |
| 2027-01-01 12:04:55 | Padiyathalawa (Maduru Oya) | 1.45 | 🟢 Normal | 0.028 | 🔺 Rising |
| 2027-01-01 12:11:35 | Pitabeddara (Nilwala Ganga) | 0.76 | 🟢 Normal | 0.019 | 🔺 Rising |
| 2027-01-01 12:04:27 | Horowpothana (Yan Oya) | 2.49 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2027-01-01 12:03:27 | Moragaswewa (Deduru Oya) | 0.47 | 🟢 Normal | 0.000 |  |
| 2027-01-01 12:04:49 | Yaka Wewa (Ma Oya) | 0.59 | 🟢 Normal | 0.000 |  |
| 2027-01-01 12:05:13 | Magura (Kalu Ganga) | 1.47 | 🟢 Normal | 0.000 |  |
| 2027-01-01 12:06:13 | Norwood (Kelani Ganga) | 0.71 | 🟢 Normal | 0.000 |  |
| 2027-01-01 12:03:12 | Deraniyagala (Kelani Ganga) | 0.41 | 🟢 Normal | 0.000 |  |
| 2027-01-01 12:11:13 | Panadugama (Nilwala Ganga) | 2.98 | 🟢 Normal | 0.000 |  |
| 2027-01-01 12:03:49 | Katharagama (Menik Ganga) | 0.33 | 🟢 Normal | 0.000 |  |
| 2027-01-01 12:05:59 | Badalgama (Maha Oya) | 2.21 | 🟢 Normal | 0.000 |  |
| 2027-01-01 12:04:26 | Holombuwa (Kelani Ganga) | 0.42 | 🟢 Normal | 0.000 |  |
| 2027-01-01 12:01:27 | Manampitiya (Mahaweli Ganga) | 2.60 | 🟢 Normal | 0.000 |  |
| 2027-01-01 12:21:40 | Thanthirimale (Malwathu Oya) | 1.24 | 🟢 Normal | 0.000 |  |
| 2027-01-01 12:02:08 | Peradeniya (Mahaweli Ganga) | 1.60 | 🟢 Normal | 0.000 |  |
| 2027-01-01 11:02:05 | Urawa (Nilwala Ganga) | 0.58 | 🟢 Normal | 0.000 |  |
| 2027-01-01 12:04:41 | Thanamalwila (Kirindi Oya) | 1.46 | 🟢 Normal | 0.000 |  |
| 2027-01-01 12:02:32 | Siyambalanduwa (Heda Oya) | 1.29 | 🟢 Normal | -0.010 |  |
| 2027-01-01 12:03:47 | Dunamale (Aththanagalu Oya) | 1.86 | 🟢 Normal | -0.010 |  |
| 2027-01-01 12:02:13 | Kuda Oya (Kirindi Oya) | 1.48 | 🟢 Normal | -0.010 |  |
| 2027-01-01 12:02:28 | Galgamuwa (Mee Oya) | 0.33 | 🟢 Normal | -0.010 |  |
| 2027-01-01 12:01:39 | Ellagawa (Kalu Ganga) | 4.67 | 🟢 Normal | -0.010 |  |
| 2027-01-01 12:00:51 | Nawalapitiya (Mahaweli Ganga) | 0.95 | 🟢 Normal | -0.010 |  |
| 2027-01-01 12:02:21 | Giriulla (Maha Oya) | 1.09 | 🟢 Normal | -0.010 |  |
| 2027-01-01 12:06:49 | Thalgahagoda (Nilwala Ganga) | 0.39 | 🟢 Normal | -0.010 |  |
| 2027-01-01 12:02:50 | Glencourse (Kelani Ganga) | 8.99 | 🟢 Normal | -0.010 |  |
| 2027-01-01 12:02:14 | Hanwella (Kelani Ganga) | 0.84 | 🟢 Normal | -0.021 |  |
| 2027-01-01 12:03:22 | Thaldena (Mahaweli Ganga) | 1.22 | 🟢 Normal | -0.021 |  |
| 2027-01-01 12:02:21 | Wellawaya (Kirindi Oya) | 1.36 | 🟢 Normal | -0.023 |  |
| 2027-01-01 12:02:03 | Baddegama (Gin Ganga) | 1.76 | 🟢 Normal | -0.023 |  |
| 2027-01-01 12:06:31 | Nagalagam Street (Kelani Ganga) | 0.21 | 🟢 Normal | -0.028 |  |
| 2027-01-01 12:02:09 | Kalawellawa (Millakanda) (Kalu Ganga) | 2.14 | 🟢 Normal | -0.030 |  |
| 2027-01-01 12:06:10 | Rathnapura (Kalu Ganga) | 1.20 | 🟢 Normal | -0.038 |  |
| 2027-01-01 12:03:14 | Thawalama (Gin Ganga) | 1.55 | 🟢 Normal | -0.040 |  |
| 2027-01-01 12:00:54 | Nakkala (Kumbukkan Oya) | 1.94 | 🟢 Normal | -0.079 |  |
| 2027-01-01 12:02:01 | Putupaula (Kalu Ganga) | 0.40 | 🟢 Normal | -0.087 |  |
| 2027-01-01 12:02:25 | Moraketiya (Walawe Ganga) | 1.30 | 🟢 Normal | -0.594 |  |

## River Water Level Charts by Station

### Kithulgala (Kelani Ganga)

![Kithulgala](images/stations/kithulgala.png)

### Weraganthota (Mahaweli Ganga)

![Weraganthota](images/stations/weraganthota.png)

### Padiyathalawa (Maduru Oya)

![Padiyathalawa](images/stations/padiyathalawa.png)

### Pitabeddara (Nilwala Ganga)

![Pitabeddara](images/stations/pitabeddara.png)

### Horowpothana (Yan Oya)

![Horowpothana](images/stations/horowpothana.png)

### Moragaswewa (Deduru Oya)

![Moragaswewa](images/stations/moragaswewa.png)

### Yaka Wewa (Ma Oya)

![Yaka Wewa](images/stations/yaka-wewa.png)

### Magura (Kalu Ganga)

![Magura](images/stations/magura.png)

### Norwood (Kelani Ganga)

![Norwood](images/stations/norwood.png)

### Deraniyagala (Kelani Ganga)

![Deraniyagala](images/stations/deraniyagala.png)

### Panadugama (Nilwala Ganga)

![Panadugama](images/stations/panadugama.png)

### Katharagama (Menik Ganga)

![Katharagama](images/stations/katharagama.png)

### Badalgama (Maha Oya)

![Badalgama](images/stations/badalgama.png)

### Holombuwa (Kelani Ganga)

![Holombuwa](images/stations/holombuwa.png)

### Manampitiya (Mahaweli Ganga)

![Manampitiya](images/stations/manampitiya.png)

### Thanthirimale (Malwathu Oya)

![Thanthirimale](images/stations/thanthirimale.png)

### Peradeniya (Mahaweli Ganga)

![Peradeniya](images/stations/peradeniya.png)

### Urawa (Nilwala Ganga)

![Urawa](images/stations/urawa.png)

### Thanamalwila (Kirindi Oya)

![Thanamalwila](images/stations/thanamalwila.png)

### Siyambalanduwa (Heda Oya)

![Siyambalanduwa](images/stations/siyambalanduwa.png)

### Dunamale (Aththanagalu Oya)

![Dunamale](images/stations/dunamale.png)

### Kuda Oya (Kirindi Oya)

![Kuda Oya](images/stations/kuda-oya.png)

### Galgamuwa (Mee Oya)

![Galgamuwa](images/stations/galgamuwa.png)

### Ellagawa (Kalu Ganga)

![Ellagawa](images/stations/ellagawa.png)

### Nawalapitiya (Mahaweli Ganga)

![Nawalapitiya](images/stations/nawalapitiya.png)

### Giriulla (Maha Oya)

![Giriulla](images/stations/giriulla.png)

### Thalgahagoda (Nilwala Ganga)

![Thalgahagoda](images/stations/thalgahagoda.png)

### Glencourse (Kelani Ganga)

![Glencourse](images/stations/glencourse.png)

### Hanwella (Kelani Ganga)

![Hanwella](images/stations/hanwella.png)

### Thaldena (Mahaweli Ganga)

![Thaldena](images/stations/thaldena.png)

### Wellawaya (Kirindi Oya)

![Wellawaya](images/stations/wellawaya.png)

### Baddegama (Gin Ganga)

![Baddegama](images/stations/baddegama.png)

### Nagalagam Street (Kelani Ganga)

![Nagalagam Street](images/stations/nagalagam-street.png)

### Kalawellawa (Millakanda) (Kalu Ganga)

![Kalawellawa (Millakanda)](images/stations/kalawellawa-(millakanda).png)

### Rathnapura (Kalu Ganga)

![Rathnapura](images/stations/rathnapura.png)

### Thawalama (Gin Ganga)

![Thawalama](images/stations/thawalama.png)

### Nakkala (Kumbukkan Oya)

![Nakkala](images/stations/nakkala.png)

### Putupaula (Kalu Ganga)

![Putupaula](images/stations/putupaula.png)

### Moraketiya (Walawe Ganga)

![Moraketiya](images/stations/moraketiya.png)

![Maintainer](https://img.shields.io/badge/maintainer-nuuuwan-red)
![MadeWith](https://img.shields.io/badge/made_with-python-blue)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)