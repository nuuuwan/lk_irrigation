# lk_irrigation 🇱🇰

![Status: Live](https://img.shields.io/badge/status-live-brightgreen)
![LastUpdated](https://img.shields.io/badge/last_updated-2027--01--01_08:31:18-green)

Realtime Data about *River Water Levels* in Sri Lanka, from the [Irrigation Deptartment](https://www.irrigation.gov.lk)'s [Hydrology and Disaster Management](https://www.irrigation.gov.lk/web/index.php?option=com_content&view=article&id=27&Itemid=128&lang=en) Division.

- [Complete Dataset](data/rwlds) with **358,265 measurements** from **39** stations.
- [Scrape and load logic](src/lk_irrigation/rwld/RiverWaterLevelDataLoadMixin.py)
- [Original Data source](https://www.arcgis.com/apps/dashboards/2cffe83c9ff5497d97375498bdf3ff38)

🇱🇰 River water alerts: No active alerts.
Source: Sri Lanka Irrigation Department https://www.irrigation.gov.lk
Repo: https://github.com/nuuuwan/lk_irrigation
## River Water Level Map

![River Water Level Map](images/map.png)

## Latest measurements

*There were **39** measurements in the last **1 hour**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2027-01-01 08:31:18 | Holombuwa (Kelani Ganga) | 0.42 | 🟢 Normal | -0.007 |  |
| 2027-01-01 08:20:28 | Moragaswewa (Deduru Oya) | 0.48 | 🟢 Normal | -0.015 |  |
| 2027-01-01 08:13:53 | Yaka Wewa (Ma Oya) | 0.59 | 🟢 Normal | 0.000 |  |
| 2027-01-01 08:13:05 | Rathnapura (Kalu Ganga) | 1.27 | 🟢 Normal | -0.010 |  |
| 2027-01-01 08:12:46 | Thalgahagoda (Nilwala Ganga) | 0.42 | 🟢 Normal | -0.025 |  |
| 2027-01-01 08:11:55 | Thanamalwila (Kirindi Oya) | 1.47 | 🟢 Normal | 0.000 |  |
| 2027-01-01 08:10:58 | Peradeniya (Mahaweli Ganga) | 1.70 | 🟢 Normal | -0.088 |  |
| 2027-01-01 08:09:36 | Padiyathalawa (Maduru Oya) | 1.34 | 🟢 Normal | 0.000 |  |
| 2027-01-01 08:08:07 | Kithulgala (Kelani Ganga) | 1.81 | 🟢 Normal | 0.009 | 🔺 Rising |
| 2027-01-01 08:07:55 | Siyambalanduwa (Heda Oya) | 1.31 | 🟢 Normal | -0.018 |  |
| 2027-01-01 08:06:37 | Putupaula (Kalu Ganga) | 0.53 | 🟢 Normal | -0.021 |  |
| 2027-01-01 08:06:21 | Badalgama (Maha Oya) | 2.23 | 🟢 Normal | 0.000 |  |
| 2027-01-01 08:05:35 | Thaldena (Mahaweli Ganga) | 1.34 | 🟢 Normal | 0.000 |  |
| 2027-01-01 08:05:28 | Moraketiya (Walawe Ganga) | 1.80 | 🟢 Normal | 0.000 |  |
| 2027-01-01 08:05:10 | Thawalama (Gin Ganga) | 1.78 | 🟢 Normal | -0.092 |  |
| 2027-01-01 08:04:37 | Pitabeddara (Nilwala Ganga) | 0.81 | 🟢 Normal | -0.224 |  |
| 2027-01-01 08:04:10 | Galgamuwa (Mee Oya) | 0.35 | 🟢 Normal | 0.000 |  |
| 2027-01-01 08:04:03 | Panadugama (Nilwala Ganga) | 2.98 | 🟢 Normal | 0.000 |  |
| 2027-01-01 08:04:00 | Dunamale (Aththanagalu Oya) | 1.90 | 🟢 Normal | 0.000 |  |
| 2027-01-01 08:03:49 | Manampitiya (Mahaweli Ganga) | 2.50 | 🟢 Normal | 0.000 |  |
| 2027-01-01 08:03:49 | Ellagawa (Kalu Ganga) | 4.71 | 🟢 Normal | 0.030 | 🔺 Rising |
| 2027-01-01 08:03:48 | Norwood (Kelani Ganga) | 0.70 | 🟢 Normal | 0.000 |  |
| 2027-01-01 08:03:18 | Baddegama (Gin Ganga) | 1.84 | 🟢 Normal | 0.032 | 🔺 Rising |
| 2027-01-01 08:03:16 | Nawalapitiya (Mahaweli Ganga) | 0.95 | 🟢 Normal | 0.000 |  |
| 2027-01-01 08:03:15 | Deraniyagala (Kelani Ganga) | 0.43 | 🟢 Normal | 0.000 |  |
| 2027-01-01 08:03:13 | Weraganthota (Mahaweli Ganga) | -0.22 | 🟢 Normal | 0.105 | 🔺 Rising |
| 2027-01-01 08:03:07 | Katharagama (Menik Ganga) | 0.33 | 🟢 Normal | 0.000 |  |
| 2027-01-01 08:03:04 | Giriulla (Maha Oya) | 1.10 | 🟢 Normal | 0.000 |  |
| 2027-01-01 08:02:56 | Hanwella (Kelani Ganga) | 0.91 | 🟢 Normal | -0.010 |  |
| 2027-01-01 08:02:54 | Glencourse (Kelani Ganga) | 9.19 | 🟢 Normal | -0.059 |  |
| 2027-01-01 08:02:45 | Magura (Kalu Ganga) | 1.50 | 🟢 Normal | -0.011 |  |
| 2027-01-01 08:02:44 | Wellawaya (Kirindi Oya) | 1.39 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2027-01-01 08:02:39 | Kalawellawa (Millakanda) (Kalu Ganga) | 2.35 | 🟢 Normal | -0.071 |  |
| 2027-01-01 08:02:38 | Moraketiya (Walawe Ganga) | 1.80 | 🟢 Normal | 0.000 |  |
| 2027-01-01 08:02:20 | Horowpothana (Yan Oya) | 2.41 | 🟢 Normal | 0.031 | 🔺 Rising |
| 2027-01-01 08:02:10 | Kuda Oya (Kirindi Oya) | 1.50 | 🟢 Normal | 0.000 |  |
| 2027-01-01 08:00:57 | Nagalagam Street (Kelani Ganga) | 0.41 | 🟢 Normal | 0.016 | 🔺 Rising |
| 2027-01-01 08:00:43 | Nakkala (Kumbukkan Oya) | 1.70 | 🟢 Normal | 0.061 | 🔺 Rising |
| 2027-01-01 08:00:36 | Thanthirimale (Malwathu Oya) | 1.25 | 🟢 Normal | 0.000 |  |

## Latest by Station

*⌛ = Latest measurement is older than **24 hours**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2027-01-01 08:03:13 | Weraganthota (Mahaweli Ganga) | -0.22 | 🟢 Normal | 0.105 | 🔺 Rising |
| 2027-01-01 08:00:43 | Nakkala (Kumbukkan Oya) | 1.70 | 🟢 Normal | 0.061 | 🔺 Rising |
| 2027-01-01 08:03:18 | Baddegama (Gin Ganga) | 1.84 | 🟢 Normal | 0.032 | 🔺 Rising |
| 2027-01-01 08:02:20 | Horowpothana (Yan Oya) | 2.41 | 🟢 Normal | 0.031 | 🔺 Rising |
| 2027-01-01 08:03:49 | Ellagawa (Kalu Ganga) | 4.71 | 🟢 Normal | 0.030 | 🔺 Rising |
| 2027-01-01 08:00:57 | Nagalagam Street (Kelani Ganga) | 0.41 | 🟢 Normal | 0.016 | 🔺 Rising |
| 2027-01-01 08:02:44 | Wellawaya (Kirindi Oya) | 1.39 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2027-01-01 08:08:07 | Kithulgala (Kelani Ganga) | 1.81 | 🟢 Normal | 0.009 | 🔺 Rising |
| 2027-01-01 08:03:16 | Nawalapitiya (Mahaweli Ganga) | 0.95 | 🟢 Normal | 0.000 |  |
| 2027-01-01 08:13:53 | Yaka Wewa (Ma Oya) | 0.59 | 🟢 Normal | 0.000 |  |
| 2027-01-01 08:03:04 | Giriulla (Maha Oya) | 1.10 | 🟢 Normal | 0.000 |  |
| 2027-01-01 08:04:10 | Galgamuwa (Mee Oya) | 0.35 | 🟢 Normal | 0.000 |  |
| 2027-01-01 08:03:48 | Norwood (Kelani Ganga) | 0.70 | 🟢 Normal | 0.000 |  |
| 2027-01-01 08:03:15 | Deraniyagala (Kelani Ganga) | 0.43 | 🟢 Normal | 0.000 |  |
| 2027-01-01 08:04:03 | Panadugama (Nilwala Ganga) | 2.98 | 🟢 Normal | 0.000 |  |
| 2027-01-01 08:09:36 | Padiyathalawa (Maduru Oya) | 1.34 | 🟢 Normal | 0.000 |  |
| 2027-01-01 08:05:28 | Moraketiya (Walawe Ganga) | 1.80 | 🟢 Normal | 0.000 |  |
| 2027-01-01 08:04:00 | Dunamale (Aththanagalu Oya) | 1.90 | 🟢 Normal | 0.000 |  |
| 2027-01-01 08:05:35 | Thaldena (Mahaweli Ganga) | 1.34 | 🟢 Normal | 0.000 |  |
| 2027-01-01 08:03:07 | Katharagama (Menik Ganga) | 0.33 | 🟢 Normal | 0.000 |  |
| 2027-01-01 08:06:21 | Badalgama (Maha Oya) | 2.23 | 🟢 Normal | 0.000 |  |
| 2027-01-01 08:03:49 | Manampitiya (Mahaweli Ganga) | 2.50 | 🟢 Normal | 0.000 |  |
| 2027-01-01 08:00:36 | Thanthirimale (Malwathu Oya) | 1.25 | 🟢 Normal | 0.000 |  |
| 2027-01-01 07:20:32 | Urawa (Nilwala Ganga) | 0.58 | 🟢 Normal | 0.000 |  |
| 2027-01-01 08:02:10 | Kuda Oya (Kirindi Oya) | 1.50 | 🟢 Normal | 0.000 |  |
| 2027-01-01 08:11:55 | Thanamalwila (Kirindi Oya) | 1.47 | 🟢 Normal | 0.000 |  |
| 2027-01-01 08:31:18 | Holombuwa (Kelani Ganga) | 0.42 | 🟢 Normal | -0.007 |  |
| 2027-01-01 08:13:05 | Rathnapura (Kalu Ganga) | 1.27 | 🟢 Normal | -0.010 |  |
| 2027-01-01 08:02:56 | Hanwella (Kelani Ganga) | 0.91 | 🟢 Normal | -0.010 |  |
| 2027-01-01 08:02:45 | Magura (Kalu Ganga) | 1.50 | 🟢 Normal | -0.011 |  |
| 2027-01-01 08:20:28 | Moragaswewa (Deduru Oya) | 0.48 | 🟢 Normal | -0.015 |  |
| 2027-01-01 08:07:55 | Siyambalanduwa (Heda Oya) | 1.31 | 🟢 Normal | -0.018 |  |
| 2027-01-01 08:06:37 | Putupaula (Kalu Ganga) | 0.53 | 🟢 Normal | -0.021 |  |
| 2027-01-01 08:12:46 | Thalgahagoda (Nilwala Ganga) | 0.42 | 🟢 Normal | -0.025 |  |
| 2027-01-01 08:02:54 | Glencourse (Kelani Ganga) | 9.19 | 🟢 Normal | -0.059 |  |
| 2027-01-01 08:02:39 | Kalawellawa (Millakanda) (Kalu Ganga) | 2.35 | 🟢 Normal | -0.071 |  |
| 2027-01-01 08:10:58 | Peradeniya (Mahaweli Ganga) | 1.70 | 🟢 Normal | -0.088 |  |
| 2027-01-01 08:05:10 | Thawalama (Gin Ganga) | 1.78 | 🟢 Normal | -0.092 |  |
| 2027-01-01 08:04:37 | Pitabeddara (Nilwala Ganga) | 0.81 | 🟢 Normal | -0.224 |  |

## River Water Level Charts by Station

### Weraganthota (Mahaweli Ganga)

![Weraganthota](images/stations/weraganthota.png)

### Nakkala (Kumbukkan Oya)

![Nakkala](images/stations/nakkala.png)

### Baddegama (Gin Ganga)

![Baddegama](images/stations/baddegama.png)

### Horowpothana (Yan Oya)

![Horowpothana](images/stations/horowpothana.png)

### Ellagawa (Kalu Ganga)

![Ellagawa](images/stations/ellagawa.png)

### Nagalagam Street (Kelani Ganga)

![Nagalagam Street](images/stations/nagalagam-street.png)

### Wellawaya (Kirindi Oya)

![Wellawaya](images/stations/wellawaya.png)

### Kithulgala (Kelani Ganga)

![Kithulgala](images/stations/kithulgala.png)

### Nawalapitiya (Mahaweli Ganga)

![Nawalapitiya](images/stations/nawalapitiya.png)

### Yaka Wewa (Ma Oya)

![Yaka Wewa](images/stations/yaka-wewa.png)

### Giriulla (Maha Oya)

![Giriulla](images/stations/giriulla.png)

### Galgamuwa (Mee Oya)

![Galgamuwa](images/stations/galgamuwa.png)

### Norwood (Kelani Ganga)

![Norwood](images/stations/norwood.png)

### Deraniyagala (Kelani Ganga)

![Deraniyagala](images/stations/deraniyagala.png)

### Panadugama (Nilwala Ganga)

![Panadugama](images/stations/panadugama.png)

### Padiyathalawa (Maduru Oya)

![Padiyathalawa](images/stations/padiyathalawa.png)

### Moraketiya (Walawe Ganga)

![Moraketiya](images/stations/moraketiya.png)

### Dunamale (Aththanagalu Oya)

![Dunamale](images/stations/dunamale.png)

### Thaldena (Mahaweli Ganga)

![Thaldena](images/stations/thaldena.png)

### Katharagama (Menik Ganga)

![Katharagama](images/stations/katharagama.png)

### Badalgama (Maha Oya)

![Badalgama](images/stations/badalgama.png)

### Manampitiya (Mahaweli Ganga)

![Manampitiya](images/stations/manampitiya.png)

### Thanthirimale (Malwathu Oya)

![Thanthirimale](images/stations/thanthirimale.png)

### Urawa (Nilwala Ganga)

![Urawa](images/stations/urawa.png)

### Kuda Oya (Kirindi Oya)

![Kuda Oya](images/stations/kuda-oya.png)

### Thanamalwila (Kirindi Oya)

![Thanamalwila](images/stations/thanamalwila.png)

### Holombuwa (Kelani Ganga)

![Holombuwa](images/stations/holombuwa.png)

### Rathnapura (Kalu Ganga)

![Rathnapura](images/stations/rathnapura.png)

### Hanwella (Kelani Ganga)

![Hanwella](images/stations/hanwella.png)

### Magura (Kalu Ganga)

![Magura](images/stations/magura.png)

### Moragaswewa (Deduru Oya)

![Moragaswewa](images/stations/moragaswewa.png)

### Siyambalanduwa (Heda Oya)

![Siyambalanduwa](images/stations/siyambalanduwa.png)

### Putupaula (Kalu Ganga)

![Putupaula](images/stations/putupaula.png)

### Thalgahagoda (Nilwala Ganga)

![Thalgahagoda](images/stations/thalgahagoda.png)

### Glencourse (Kelani Ganga)

![Glencourse](images/stations/glencourse.png)

### Kalawellawa (Millakanda) (Kalu Ganga)

![Kalawellawa (Millakanda)](images/stations/kalawellawa-(millakanda).png)

### Peradeniya (Mahaweli Ganga)

![Peradeniya](images/stations/peradeniya.png)

### Thawalama (Gin Ganga)

![Thawalama](images/stations/thawalama.png)

### Pitabeddara (Nilwala Ganga)

![Pitabeddara](images/stations/pitabeddara.png)

![Maintainer](https://img.shields.io/badge/maintainer-nuuuwan-red)
![MadeWith](https://img.shields.io/badge/made_with-python-blue)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)