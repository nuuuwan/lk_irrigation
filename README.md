# lk_irrigation 🇱🇰

![Status: Live](https://img.shields.io/badge/status-live-brightgreen)
![LastUpdated](https://img.shields.io/badge/last_updated-2027--01--01_11:32:52-green)

Realtime Data about *River Water Levels* in Sri Lanka, from the [Irrigation Deptartment](https://www.irrigation.gov.lk)'s [Hydrology and Disaster Management](https://www.irrigation.gov.lk/web/index.php?option=com_content&view=article&id=27&Itemid=128&lang=en) Division.

- [Complete Dataset](data/rwlds) with **358,385 measurements** from **39** stations.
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
| 2027-01-01 11:32:52 | Moragaswewa (Deduru Oya) | 0.47 | 🟢 Normal | 0.000 |  |
| 2027-01-01 11:18:29 | Putupaula (Kalu Ganga) | 0.46 | 🟢 Normal | -0.030 |  |
| 2027-01-01 11:11:57 | Moraketiya (Walawe Ganga) | 1.80 | 🟢 Normal | 0.000 |  |
| 2027-01-01 11:10:52 | Baddegama (Gin Ganga) | 1.78 | 🟢 Normal | -0.028 |  |
| 2027-01-01 11:09:46 | Wellawaya (Kirindi Oya) | 1.38 | 🟢 Normal | 0.000 |  |
| 2027-01-01 11:08:55 | Thalgahagoda (Nilwala Ganga) | 0.40 | 🟢 Normal | -0.010 |  |
| 2027-01-01 11:07:28 | Pitabeddara (Nilwala Ganga) | 0.74 | 🟢 Normal | -0.019 |  |
| 2027-01-01 11:06:10 | Yaka Wewa (Ma Oya) | 0.59 | 🟢 Normal | 0.000 |  |
| 2027-01-01 11:05:52 | Norwood (Kelani Ganga) | 0.71 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2027-01-01 11:05:36 | Horowpothana (Yan Oya) | 2.48 | 🟢 Normal | 0.020 | 🔺 Rising |
| 2027-01-01 11:05:31 | Thaldena (Mahaweli Ganga) | 1.24 | 🟢 Normal | -0.039 |  |
| 2027-01-01 11:05:14 | Glencourse (Kelani Ganga) | 9.00 | 🟢 Normal | 0.000 |  |
| 2027-01-01 11:05:05 | Holombuwa (Kelani Ganga) | 0.42 | 🟢 Normal | 0.000 |  |
| 2027-01-01 11:04:55 | Peradeniya (Mahaweli Ganga) | 1.60 | 🟢 Normal | -0.048 |  |
| 2027-01-01 11:04:51 | Panadugama (Nilwala Ganga) | 2.98 | 🟢 Normal | 0.000 |  |
| 2027-01-01 11:04:49 | Badalgama (Maha Oya) | 2.21 | 🟢 Normal | 0.000 |  |
| 2027-01-01 11:04:43 | Deraniyagala (Kelani Ganga) | 0.41 | 🟢 Normal | -0.019 |  |
| 2027-01-01 11:03:51 | Giriulla (Maha Oya) | 1.10 | 🟢 Normal | 0.000 |  |
| 2027-01-01 11:03:51 | Hanwella (Kelani Ganga) | 0.86 | 🟢 Normal | -0.020 |  |
| 2027-01-01 11:03:40 | Thanamalwila (Kirindi Oya) | 1.46 | 🟢 Normal | -0.013 |  |
| 2027-01-01 11:03:37 | Rathnapura (Kalu Ganga) | 1.24 | 🟢 Normal | -0.011 |  |
| 2027-01-01 11:03:20 | Thawalama (Gin Ganga) | 1.59 | 🟢 Normal | -0.077 |  |
| 2027-01-01 11:03:09 | Galgamuwa (Mee Oya) | 0.34 | 🟢 Normal | -0.012 |  |
| 2027-01-01 11:02:48 | Kuda Oya (Kirindi Oya) | 1.49 | 🟢 Normal | 0.000 |  |
| 2027-01-01 11:02:36 | Ellagawa (Kalu Ganga) | 4.68 | 🟢 Normal | -0.010 |  |
| 2027-01-01 11:02:36 | Dunamale (Aththanagalu Oya) | 1.87 | 🟢 Normal | -0.011 |  |
| 2027-01-01 11:02:31 | Kalawellawa (Millakanda) (Kalu Ganga) | 2.17 | 🟢 Normal | -0.040 |  |
| 2027-01-01 11:02:20 | Weraganthota (Mahaweli Ganga) | -0.29 | 🟢 Normal | 0.128 | 🔺 Rising |
| 2027-01-01 11:02:19 | Nawalapitiya (Mahaweli Ganga) | 0.96 | 🟢 Normal | 0.000 |  |
| 2027-01-01 11:02:14 | Magura (Kalu Ganga) | 1.47 | 🟢 Normal | -0.010 |  |
| 2027-01-01 11:02:05 | Urawa (Nilwala Ganga) | 0.58 | 🟢 Normal | 0.000 |  |
| 2027-01-01 11:01:23 | Padiyathalawa (Maduru Oya) | 1.42 | 🟢 Normal | 0.020 | 🔺 Rising |
| 2027-01-01 11:01:09 | Siyambalanduwa (Heda Oya) | 1.30 | 🟢 Normal | 0.000 |  |
| 2027-01-01 11:01:07 | Katharagama (Menik Ganga) | 0.33 | 🟢 Normal | 0.000 |  |
| 2027-01-01 11:01:07 | Nagalagam Street (Kelani Ganga) | 0.24 | 🟢 Normal | -0.124 |  |
| 2027-01-01 11:00:43 | Thanthirimale (Malwathu Oya) | 1.24 | 🟢 Normal | -0.010 |  |
| 2027-01-01 11:00:40 | Manampitiya (Mahaweli Ganga) | 2.60 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2027-01-01 11:00:19 | Nakkala (Kumbukkan Oya) | 2.02 | 🟢 Normal | -0.103 |  |

## Latest by Station

*⌛ = Latest measurement is older than **24 hours**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2027-01-01 11:02:20 | Weraganthota (Mahaweli Ganga) | -0.29 | 🟢 Normal | 0.128 | 🔺 Rising |
| 2027-01-01 11:01:23 | Padiyathalawa (Maduru Oya) | 1.42 | 🟢 Normal | 0.020 | 🔺 Rising |
| 2027-01-01 11:05:36 | Horowpothana (Yan Oya) | 2.48 | 🟢 Normal | 0.020 | 🔺 Rising |
| 2027-01-01 11:05:52 | Norwood (Kelani Ganga) | 0.71 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2027-01-01 11:00:40 | Manampitiya (Mahaweli Ganga) | 2.60 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2027-01-01 11:09:46 | Wellawaya (Kirindi Oya) | 1.38 | 🟢 Normal | 0.000 |  |
| 2027-01-01 11:32:52 | Moragaswewa (Deduru Oya) | 0.47 | 🟢 Normal | 0.000 |  |
| 2027-01-01 11:02:19 | Nawalapitiya (Mahaweli Ganga) | 0.96 | 🟢 Normal | 0.000 |  |
| 2027-01-01 11:06:10 | Yaka Wewa (Ma Oya) | 0.59 | 🟢 Normal | 0.000 |  |
| 2027-01-01 11:03:51 | Giriulla (Maha Oya) | 1.10 | 🟢 Normal | 0.000 |  |
| 2027-01-01 11:04:51 | Panadugama (Nilwala Ganga) | 2.98 | 🟢 Normal | 0.000 |  |
| 2027-01-01 11:05:14 | Glencourse (Kelani Ganga) | 9.00 | 🟢 Normal | 0.000 |  |
| 2027-01-01 11:11:57 | Moraketiya (Walawe Ganga) | 1.80 | 🟢 Normal | 0.000 |  |
| 2027-01-01 11:01:09 | Siyambalanduwa (Heda Oya) | 1.30 | 🟢 Normal | 0.000 |  |
| 2027-01-01 11:01:07 | Katharagama (Menik Ganga) | 0.33 | 🟢 Normal | 0.000 |  |
| 2027-01-01 11:04:49 | Badalgama (Maha Oya) | 2.21 | 🟢 Normal | 0.000 |  |
| 2027-01-01 11:05:05 | Holombuwa (Kelani Ganga) | 0.42 | 🟢 Normal | 0.000 |  |
| 2027-01-01 11:02:05 | Urawa (Nilwala Ganga) | 0.58 | 🟢 Normal | 0.000 |  |
| 2027-01-01 11:02:48 | Kuda Oya (Kirindi Oya) | 1.49 | 🟢 Normal | 0.000 |  |
| 2027-01-01 11:02:36 | Ellagawa (Kalu Ganga) | 4.68 | 🟢 Normal | -0.010 |  |
| 2027-01-01 11:08:55 | Thalgahagoda (Nilwala Ganga) | 0.40 | 🟢 Normal | -0.010 |  |
| 2027-01-01 11:00:43 | Thanthirimale (Malwathu Oya) | 1.24 | 🟢 Normal | -0.010 |  |
| 2027-01-01 11:02:14 | Magura (Kalu Ganga) | 1.47 | 🟢 Normal | -0.010 |  |
| 2027-01-01 11:02:36 | Dunamale (Aththanagalu Oya) | 1.87 | 🟢 Normal | -0.011 |  |
| 2027-01-01 11:03:37 | Rathnapura (Kalu Ganga) | 1.24 | 🟢 Normal | -0.011 |  |
| 2027-01-01 11:03:09 | Galgamuwa (Mee Oya) | 0.34 | 🟢 Normal | -0.012 |  |
| 2027-01-01 11:03:40 | Thanamalwila (Kirindi Oya) | 1.46 | 🟢 Normal | -0.013 |  |
| 2027-01-01 11:07:28 | Pitabeddara (Nilwala Ganga) | 0.74 | 🟢 Normal | -0.019 |  |
| 2027-01-01 11:04:43 | Deraniyagala (Kelani Ganga) | 0.41 | 🟢 Normal | -0.019 |  |
| 2027-01-01 11:03:51 | Hanwella (Kelani Ganga) | 0.86 | 🟢 Normal | -0.020 |  |
| 2027-01-01 11:10:52 | Baddegama (Gin Ganga) | 1.78 | 🟢 Normal | -0.028 |  |
| 2027-01-01 11:18:29 | Putupaula (Kalu Ganga) | 0.46 | 🟢 Normal | -0.030 |  |
| 2027-01-01 11:05:31 | Thaldena (Mahaweli Ganga) | 1.24 | 🟢 Normal | -0.039 |  |
| 2027-01-01 11:02:31 | Kalawellawa (Millakanda) (Kalu Ganga) | 2.17 | 🟢 Normal | -0.040 |  |
| 2027-01-01 11:04:55 | Peradeniya (Mahaweli Ganga) | 1.60 | 🟢 Normal | -0.048 |  |
| 2027-01-01 11:03:20 | Thawalama (Gin Ganga) | 1.59 | 🟢 Normal | -0.077 |  |
| 2027-01-01 10:07:05 | Kithulgala (Kelani Ganga) | 1.17 | 🟢 Normal | -0.103 |  |
| 2027-01-01 11:00:19 | Nakkala (Kumbukkan Oya) | 2.02 | 🟢 Normal | -0.103 |  |
| 2027-01-01 11:01:07 | Nagalagam Street (Kelani Ganga) | 0.24 | 🟢 Normal | -0.124 |  |

## River Water Level Charts by Station

### Weraganthota (Mahaweli Ganga)

![Weraganthota](images/stations/weraganthota.png)

### Padiyathalawa (Maduru Oya)

![Padiyathalawa](images/stations/padiyathalawa.png)

### Horowpothana (Yan Oya)

![Horowpothana](images/stations/horowpothana.png)

### Norwood (Kelani Ganga)

![Norwood](images/stations/norwood.png)

### Manampitiya (Mahaweli Ganga)

![Manampitiya](images/stations/manampitiya.png)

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

### Panadugama (Nilwala Ganga)

![Panadugama](images/stations/panadugama.png)

### Glencourse (Kelani Ganga)

![Glencourse](images/stations/glencourse.png)

### Moraketiya (Walawe Ganga)

![Moraketiya](images/stations/moraketiya.png)

### Siyambalanduwa (Heda Oya)

![Siyambalanduwa](images/stations/siyambalanduwa.png)

### Katharagama (Menik Ganga)

![Katharagama](images/stations/katharagama.png)

### Badalgama (Maha Oya)

![Badalgama](images/stations/badalgama.png)

### Holombuwa (Kelani Ganga)

![Holombuwa](images/stations/holombuwa.png)

### Urawa (Nilwala Ganga)

![Urawa](images/stations/urawa.png)

### Kuda Oya (Kirindi Oya)

![Kuda Oya](images/stations/kuda-oya.png)

### Ellagawa (Kalu Ganga)

![Ellagawa](images/stations/ellagawa.png)

### Thalgahagoda (Nilwala Ganga)

![Thalgahagoda](images/stations/thalgahagoda.png)

### Thanthirimale (Malwathu Oya)

![Thanthirimale](images/stations/thanthirimale.png)

### Magura (Kalu Ganga)

![Magura](images/stations/magura.png)

### Dunamale (Aththanagalu Oya)

![Dunamale](images/stations/dunamale.png)

### Rathnapura (Kalu Ganga)

![Rathnapura](images/stations/rathnapura.png)

### Galgamuwa (Mee Oya)

![Galgamuwa](images/stations/galgamuwa.png)

### Thanamalwila (Kirindi Oya)

![Thanamalwila](images/stations/thanamalwila.png)

### Pitabeddara (Nilwala Ganga)

![Pitabeddara](images/stations/pitabeddara.png)

### Deraniyagala (Kelani Ganga)

![Deraniyagala](images/stations/deraniyagala.png)

### Hanwella (Kelani Ganga)

![Hanwella](images/stations/hanwella.png)

### Baddegama (Gin Ganga)

![Baddegama](images/stations/baddegama.png)

### Putupaula (Kalu Ganga)

![Putupaula](images/stations/putupaula.png)

### Thaldena (Mahaweli Ganga)

![Thaldena](images/stations/thaldena.png)

### Kalawellawa (Millakanda) (Kalu Ganga)

![Kalawellawa (Millakanda)](images/stations/kalawellawa-(millakanda).png)

### Peradeniya (Mahaweli Ganga)

![Peradeniya](images/stations/peradeniya.png)

### Thawalama (Gin Ganga)

![Thawalama](images/stations/thawalama.png)

### Kithulgala (Kelani Ganga)

![Kithulgala](images/stations/kithulgala.png)

### Nakkala (Kumbukkan Oya)

![Nakkala](images/stations/nakkala.png)

### Nagalagam Street (Kelani Ganga)

![Nagalagam Street](images/stations/nagalagam-street.png)

![Maintainer](https://img.shields.io/badge/maintainer-nuuuwan-red)
![MadeWith](https://img.shields.io/badge/made_with-python-blue)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)