# lk_irrigation 🇱🇰

![Status: Live](https://img.shields.io/badge/status-live-brightgreen)
![LastUpdated](https://img.shields.io/badge/last_updated-2027--01--01_19:19:34-green)

Realtime Data about *River Water Levels* in Sri Lanka, from the [Irrigation Deptartment](https://www.irrigation.gov.lk)'s [Hydrology and Disaster Management](https://www.irrigation.gov.lk/web/index.php?option=com_content&view=article&id=27&Itemid=128&lang=en) Division.

- [Complete Dataset](data/rwlds) with **358,692 measurements** from **39** stations.
- [Scrape and load logic](src/lk_irrigation/rwld/RiverWaterLevelDataLoadMixin.py)
- [Original Data source](https://www.arcgis.com/apps/dashboards/2cffe83c9ff5497d97375498bdf3ff38)

🇱🇰 River water alerts: No active alerts.
Source: Sri Lanka Irrigation Department https://www.irrigation.gov.lk
Repo: https://github.com/nuuuwan/lk_irrigation
## River Water Level Map

![River Water Level Map](images/map.png)

## Latest measurements

*There were **37** measurements in the last **1 hour**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2027-01-01 19:19:34 | Yaka Wewa (Ma Oya) | 0.58 | 🟢 Normal | 0.000 |  |
| 2027-01-01 19:12:39 | Putupaula (Kalu Ganga) | 0.41 | 🟢 Normal | 0.008 | 🔺 Rising |
| 2027-01-01 19:11:49 | Urawa (Nilwala Ganga) | 0.57 | 🟢 Normal | 0.000 |  |
| 2027-01-01 19:11:35 | Thalgahagoda (Nilwala Ganga) | 0.26 | 🟢 Normal | -0.051 |  |
| 2027-01-01 19:09:56 | Moraketiya (Walawe Ganga) | 0.99 | 🟢 Normal | 0.000 |  |
| 2027-01-01 19:09:37 | Moragaswewa (Deduru Oya) | 0.42 | 🟢 Normal | 0.000 |  |
| 2027-01-01 19:09:23 | Manampitiya (Mahaweli Ganga) | 2.65 | 🟢 Normal | 0.018 | 🔺 Rising |
| 2027-01-01 19:08:56 | Padiyathalawa (Maduru Oya) | 1.42 | 🟢 Normal | 0.000 |  |
| 2027-01-01 19:08:27 | Glencourse (Kelani Ganga) | 8.99 | 🟢 Normal | -0.009 |  |
| 2027-01-01 19:06:51 | Urawa (Nilwala Ganga) | 0.57 | 🟢 Normal | 0.000 |  |
| 2027-01-01 19:06:46 | Kalawellawa (Millakanda) (Kalu Ganga) | 1.96 | 🟢 Normal | -0.019 |  |
| 2027-01-01 19:06:23 | Thawalama (Gin Ganga) | 1.50 | 🟢 Normal | 0.019 | 🔺 Rising |
| 2027-01-01 19:06:14 | Hanwella (Kelani Ganga) | 0.76 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2027-01-01 19:05:36 | Baddegama (Gin Ganga) | 1.47 | 🟢 Normal | -0.081 |  |
| 2027-01-01 19:05:21 | Pitabeddara (Nilwala Ganga) | 0.75 | 🟢 Normal | -0.010 |  |
| 2027-01-01 19:05:09 | Katharagama (Menik Ganga) | 0.33 | 🟢 Normal | 0.000 |  |
| 2027-01-01 19:04:47 | Rathnapura (Kalu Ganga) | 1.22 | 🟢 Normal | 0.030 | 🔺 Rising |
| 2027-01-01 19:04:30 | Moragaswewa (Deduru Oya) | 0.42 | 🟢 Normal | 0.000 |  |
| 2027-01-01 19:04:27 | Norwood (Kelani Ganga) | 0.68 | 🟢 Normal | 0.000 |  |
| 2027-01-01 19:04:27 | Siyambalanduwa (Heda Oya) | 1.22 | 🟢 Normal | -0.010 |  |
| 2027-01-01 19:04:22 | Deraniyagala (Kelani Ganga) | 0.43 | 🟢 Normal | 0.020 | 🔺 Rising |
| 2027-01-01 19:04:05 | Kithulgala (Kelani Ganga) | 1.94 | 🟢 Normal | 0.193 | 🔺 Rising |
| 2027-01-01 19:04:02 | Peradeniya (Mahaweli Ganga) | 1.50 | 🟢 Normal | 0.000 |  |
| 2027-01-01 19:03:52 | Thaldena (Mahaweli Ganga) | 1.08 | 🟢 Normal | -0.010 |  |
| 2027-01-01 19:03:29 | Badalgama (Maha Oya) | 2.19 | 🟢 Normal | 0.000 |  |
| 2027-01-01 19:03:16 | Giriulla (Maha Oya) | 1.09 | 🟢 Normal | 0.000 |  |
| 2027-01-01 19:02:55 | Horowpothana (Yan Oya) | 2.49 | 🟢 Normal | 0.000 |  |
| 2027-01-01 19:02:49 | Ellagawa (Kalu Ganga) | 4.61 | 🟢 Normal | 0.000 |  |
| 2027-01-01 19:02:35 | Holombuwa (Kelani Ganga) | 0.41 | 🟢 Normal | -0.015 |  |
| 2027-01-01 19:02:27 | Dunamale (Aththanagalu Oya) | 1.74 | 🟢 Normal | -0.020 |  |
| 2027-01-01 19:02:02 | Nagalagam Street (Kelani Ganga) | 0.46 | 🟢 Normal | 0.000 |  |
| 2027-01-01 19:01:53 | Magura (Kalu Ganga) | 1.43 | 🟢 Normal | -0.010 |  |
| 2027-01-01 19:01:13 | Kuda Oya (Kirindi Oya) | 1.47 | 🟢 Normal | 0.000 |  |
| 2027-01-01 19:00:40 | Thanamalwila (Kirindi Oya) | 1.42 | 🟢 Normal | 0.000 |  |
| 2027-01-01 19:00:22 | Nawalapitiya (Mahaweli Ganga) | 0.94 | 🟢 Normal | 0.000 |  |
| 2027-01-01 19:00:20 | Nakkala (Kumbukkan Oya) | 1.63 | 🟢 Normal | -0.040 |  |
| 2027-01-01 19:00:15 | Wellawaya (Kirindi Oya) | 1.25 | 🟢 Normal | 0.000 |  |

## Latest by Station

*⌛ = Latest measurement is older than **24 hours**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2027-01-01 18:02:45 | Weraganthota (Mahaweli Ganga) | -0.48 | 🟢 Normal | 0.198 | 🔺 Rising |
| 2027-01-01 19:04:05 | Kithulgala (Kelani Ganga) | 1.94 | 🟢 Normal | 0.193 | 🔺 Rising |
| 2027-01-01 19:04:47 | Rathnapura (Kalu Ganga) | 1.22 | 🟢 Normal | 0.030 | 🔺 Rising |
| 2027-01-01 19:04:22 | Deraniyagala (Kelani Ganga) | 0.43 | 🟢 Normal | 0.020 | 🔺 Rising |
| 2027-01-01 19:06:23 | Thawalama (Gin Ganga) | 1.50 | 🟢 Normal | 0.019 | 🔺 Rising |
| 2027-01-01 19:09:23 | Manampitiya (Mahaweli Ganga) | 2.65 | 🟢 Normal | 0.018 | 🔺 Rising |
| 2027-01-01 19:06:14 | Hanwella (Kelani Ganga) | 0.76 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2027-01-01 19:12:39 | Putupaula (Kalu Ganga) | 0.41 | 🟢 Normal | 0.008 | 🔺 Rising |
| 2027-01-01 19:00:15 | Wellawaya (Kirindi Oya) | 1.25 | 🟢 Normal | 0.000 |  |
| 2027-01-01 19:09:37 | Moragaswewa (Deduru Oya) | 0.42 | 🟢 Normal | 0.000 |  |
| 2027-01-01 19:00:22 | Nawalapitiya (Mahaweli Ganga) | 0.94 | 🟢 Normal | 0.000 |  |
| 2027-01-01 19:19:34 | Yaka Wewa (Ma Oya) | 0.58 | 🟢 Normal | 0.000 |  |
| 2027-01-01 19:03:16 | Giriulla (Maha Oya) | 1.09 | 🟢 Normal | 0.000 |  |
| 2027-01-01 19:02:55 | Horowpothana (Yan Oya) | 2.49 | 🟢 Normal | 0.000 |  |
| 2027-01-01 18:00:10 | Galgamuwa (Mee Oya) | 0.32 | 🟢 Normal | 0.000 |  |
| 2027-01-01 19:04:27 | Norwood (Kelani Ganga) | 0.68 | 🟢 Normal | 0.000 |  |
| 2027-01-01 19:02:49 | Ellagawa (Kalu Ganga) | 4.61 | 🟢 Normal | 0.000 |  |
| 2027-01-01 19:08:56 | Padiyathalawa (Maduru Oya) | 1.42 | 🟢 Normal | 0.000 |  |
| 2027-01-01 19:02:02 | Nagalagam Street (Kelani Ganga) | 0.46 | 🟢 Normal | 0.000 |  |
| 2027-01-01 19:09:56 | Moraketiya (Walawe Ganga) | 0.99 | 🟢 Normal | 0.000 |  |
| 2027-01-01 19:05:09 | Katharagama (Menik Ganga) | 0.33 | 🟢 Normal | 0.000 |  |
| 2027-01-01 19:03:29 | Badalgama (Maha Oya) | 2.19 | 🟢 Normal | 0.000 |  |
| 2027-01-01 19:04:02 | Peradeniya (Mahaweli Ganga) | 1.50 | 🟢 Normal | 0.000 |  |
| 2027-01-01 19:11:49 | Urawa (Nilwala Ganga) | 0.57 | 🟢 Normal | 0.000 |  |
| 2027-01-01 19:01:13 | Kuda Oya (Kirindi Oya) | 1.47 | 🟢 Normal | 0.000 |  |
| 2027-01-01 19:00:40 | Thanamalwila (Kirindi Oya) | 1.42 | 🟢 Normal | 0.000 |  |
| 2027-01-01 19:08:27 | Glencourse (Kelani Ganga) | 8.99 | 🟢 Normal | -0.009 |  |
| 2027-01-01 19:01:53 | Magura (Kalu Ganga) | 1.43 | 🟢 Normal | -0.010 |  |
| 2027-01-01 18:06:37 | Panadugama (Nilwala Ganga) | 2.86 | 🟢 Normal | -0.010 |  |
| 2027-01-01 19:04:27 | Siyambalanduwa (Heda Oya) | 1.22 | 🟢 Normal | -0.010 |  |
| 2027-01-01 18:00:07 | Thanthirimale (Malwathu Oya) | 1.19 | 🟢 Normal | -0.010 |  |
| 2027-01-01 19:05:21 | Pitabeddara (Nilwala Ganga) | 0.75 | 🟢 Normal | -0.010 |  |
| 2027-01-01 19:03:52 | Thaldena (Mahaweli Ganga) | 1.08 | 🟢 Normal | -0.010 |  |
| 2027-01-01 19:02:35 | Holombuwa (Kelani Ganga) | 0.41 | 🟢 Normal | -0.015 |  |
| 2027-01-01 19:06:46 | Kalawellawa (Millakanda) (Kalu Ganga) | 1.96 | 🟢 Normal | -0.019 |  |
| 2027-01-01 19:02:27 | Dunamale (Aththanagalu Oya) | 1.74 | 🟢 Normal | -0.020 |  |
| 2027-01-01 19:00:20 | Nakkala (Kumbukkan Oya) | 1.63 | 🟢 Normal | -0.040 |  |
| 2027-01-01 19:11:35 | Thalgahagoda (Nilwala Ganga) | 0.26 | 🟢 Normal | -0.051 |  |
| 2027-01-01 19:05:36 | Baddegama (Gin Ganga) | 1.47 | 🟢 Normal | -0.081 |  |

## River Water Level Charts by Station

### Weraganthota (Mahaweli Ganga)

![Weraganthota](images/stations/weraganthota.png)

### Kithulgala (Kelani Ganga)

![Kithulgala](images/stations/kithulgala.png)

### Rathnapura (Kalu Ganga)

![Rathnapura](images/stations/rathnapura.png)

### Deraniyagala (Kelani Ganga)

![Deraniyagala](images/stations/deraniyagala.png)

### Thawalama (Gin Ganga)

![Thawalama](images/stations/thawalama.png)

### Manampitiya (Mahaweli Ganga)

![Manampitiya](images/stations/manampitiya.png)

### Hanwella (Kelani Ganga)

![Hanwella](images/stations/hanwella.png)

### Putupaula (Kalu Ganga)

![Putupaula](images/stations/putupaula.png)

### Wellawaya (Kirindi Oya)

![Wellawaya](images/stations/wellawaya.png)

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

### Norwood (Kelani Ganga)

![Norwood](images/stations/norwood.png)

### Ellagawa (Kalu Ganga)

![Ellagawa](images/stations/ellagawa.png)

### Padiyathalawa (Maduru Oya)

![Padiyathalawa](images/stations/padiyathalawa.png)

### Nagalagam Street (Kelani Ganga)

![Nagalagam Street](images/stations/nagalagam-street.png)

### Moraketiya (Walawe Ganga)

![Moraketiya](images/stations/moraketiya.png)

### Katharagama (Menik Ganga)

![Katharagama](images/stations/katharagama.png)

### Badalgama (Maha Oya)

![Badalgama](images/stations/badalgama.png)

### Peradeniya (Mahaweli Ganga)

![Peradeniya](images/stations/peradeniya.png)

### Urawa (Nilwala Ganga)

![Urawa](images/stations/urawa.png)

### Kuda Oya (Kirindi Oya)

![Kuda Oya](images/stations/kuda-oya.png)

### Thanamalwila (Kirindi Oya)

![Thanamalwila](images/stations/thanamalwila.png)

### Glencourse (Kelani Ganga)

![Glencourse](images/stations/glencourse.png)

### Magura (Kalu Ganga)

![Magura](images/stations/magura.png)

### Panadugama (Nilwala Ganga)

![Panadugama](images/stations/panadugama.png)

### Siyambalanduwa (Heda Oya)

![Siyambalanduwa](images/stations/siyambalanduwa.png)

### Thanthirimale (Malwathu Oya)

![Thanthirimale](images/stations/thanthirimale.png)

### Pitabeddara (Nilwala Ganga)

![Pitabeddara](images/stations/pitabeddara.png)

### Thaldena (Mahaweli Ganga)

![Thaldena](images/stations/thaldena.png)

### Holombuwa (Kelani Ganga)

![Holombuwa](images/stations/holombuwa.png)

### Kalawellawa (Millakanda) (Kalu Ganga)

![Kalawellawa (Millakanda)](images/stations/kalawellawa-(millakanda).png)

### Dunamale (Aththanagalu Oya)

![Dunamale](images/stations/dunamale.png)

### Nakkala (Kumbukkan Oya)

![Nakkala](images/stations/nakkala.png)

### Thalgahagoda (Nilwala Ganga)

![Thalgahagoda](images/stations/thalgahagoda.png)

### Baddegama (Gin Ganga)

![Baddegama](images/stations/baddegama.png)

![Maintainer](https://img.shields.io/badge/maintainer-nuuuwan-red)
![MadeWith](https://img.shields.io/badge/made_with-python-blue)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)