# lk_irrigation 🇱🇰

![Status: Live](https://img.shields.io/badge/status-live-brightgreen)
![LastUpdated](https://img.shields.io/badge/last_updated-2027--01--01_17:22:25-green)

Realtime Data about *River Water Levels* in Sri Lanka, from the [Irrigation Deptartment](https://www.irrigation.gov.lk)'s [Hydrology and Disaster Management](https://www.irrigation.gov.lk/web/index.php?option=com_content&view=article&id=27&Itemid=128&lang=en) Division.

- [Complete Dataset](data/rwlds) with **358,617 measurements** from **39** stations.
- [Scrape and load logic](src/lk_irrigation/rwld/RiverWaterLevelDataLoadMixin.py)
- [Original Data source](https://www.arcgis.com/apps/dashboards/2cffe83c9ff5497d97375498bdf3ff38)

🇱🇰 River water alerts: No active alerts.
Source: Sri Lanka Irrigation Department https://www.irrigation.gov.lk
Repo: https://github.com/nuuuwan/lk_irrigation
## River Water Level Map

![River Water Level Map](images/map.png)

## Latest measurements

*There were **40** measurements in the last **1 hour**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2027-01-01 17:22:25 | Baddegama (Gin Ganga) | 1.61 | 🟢 Normal | -0.250 |  |
| 2027-01-01 17:22:24 | Peradeniya (Mahaweli Ganga) | 1.45 | 🟢 Normal | 0.000 |  |
| 2027-01-01 17:20:06 | Badalgama (Maha Oya) | 2.20 | 🟢 Normal | 0.000 |  |
| 2027-01-01 17:20:01 | Baddegama (Gin Ganga) | 1.62 | 🟢 Normal | -0.250 |  |
| 2027-01-01 17:14:44 | Galgamuwa (Mee Oya) | 0.32 | 🟢 Normal | -0.009 |  |
| 2027-01-01 17:11:46 | Moraketiya (Walawe Ganga) | 1.00 | 🟢 Normal | 0.000 |  |
| 2027-01-01 17:09:56 | Urawa (Nilwala Ganga) | 0.57 | 🟢 Normal | -0.014 |  |
| 2027-01-01 17:09:25 | Hanwella (Kelani Ganga) | 0.74 | 🟢 Normal | -2.927 |  |
| 2027-01-01 17:08:22 | Thawalama (Gin Ganga) | 1.49 | 🟢 Normal | -0.010 |  |
| 2027-01-01 17:07:22 | Hanwella (Kelani Ganga) | 0.84 | 🟢 Normal | -2.927 |  |
| 2027-01-01 17:05:59 | Holombuwa (Kelani Ganga) | 0.42 | 🟢 Normal | 0.000 |  |
| 2027-01-01 17:05:31 | Padiyathalawa (Maduru Oya) | 1.45 | 🟢 Normal | -0.009 |  |
| 2027-01-01 17:05:28 | Panadugama (Nilwala Ganga) | 2.87 | 🟢 Normal | -0.021 |  |
| 2027-01-01 17:04:54 | Wellawaya (Kirindi Oya) | 1.24 | 🟢 Normal | -0.030 |  |
| 2027-01-01 17:04:37 | Pitabeddara (Nilwala Ganga) | 0.76 | 🟢 Normal | -0.011 |  |
| 2027-01-01 17:04:21 | Deraniyagala (Kelani Ganga) | 0.41 | 🟢 Normal | -0.019 |  |
| 2027-01-01 17:04:15 | Horowpothana (Yan Oya) | 2.49 | 🟢 Normal | 0.000 |  |
| 2027-01-01 17:04:02 | Thaldena (Mahaweli Ganga) | 1.10 | 🟢 Normal | -0.019 |  |
| 2027-01-01 17:03:47 | Rathnapura (Kalu Ganga) | 1.17 | 🟢 Normal | 0.032 | 🔺 Rising |
| 2027-01-01 17:03:11 | Giriulla (Maha Oya) | 1.09 | 🟢 Normal | 0.000 |  |
| 2027-01-01 17:03:10 | Ellagawa (Kalu Ganga) | 4.62 | 🟢 Normal | -0.011 |  |
| 2027-01-01 17:02:58 | Katharagama (Menik Ganga) | 0.33 | 🟢 Normal | 0.000 |  |
| 2027-01-01 17:02:53 | Norwood (Kelani Ganga) | 0.68 | 🟢 Normal | -0.024 |  |
| 2027-01-01 17:02:52 | Thanamalwila (Kirindi Oya) | 1.44 | 🟢 Normal | 0.000 |  |
| 2027-01-01 17:02:45 | Kalawellawa (Millakanda) (Kalu Ganga) | 2.00 | 🟢 Normal | -0.030 |  |
| 2027-01-01 17:02:40 | Putupaula (Kalu Ganga) | 0.39 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2027-01-01 17:02:31 | Thalgahagoda (Nilwala Ganga) | 0.29 | 🟢 Normal | -0.010 |  |
| 2027-01-01 17:02:27 | Magura (Kalu Ganga) | 1.44 | 🟢 Normal | 0.000 |  |
| 2027-01-01 17:02:25 | Kuda Oya (Kirindi Oya) | 1.47 | 🟢 Normal | 0.000 |  |
| 2027-01-01 17:02:14 | Glencourse (Kelani Ganga) | 9.10 | 🟢 Normal | -0.011 |  |
| 2027-01-01 17:02:03 | Weraganthota (Mahaweli Ganga) | -0.68 | 🟢 Normal | -0.100 |  |
| 2027-01-01 17:01:56 | Nakkala (Kumbukkan Oya) | 1.69 | 🟢 Normal | -0.029 |  |
| 2027-01-01 17:01:45 | Dunamale (Aththanagalu Oya) | 1.79 | 🟢 Normal | -0.020 |  |
| 2027-01-01 17:01:38 | Yaka Wewa (Ma Oya) | 0.58 | 🟢 Normal | 0.000 |  |
| 2027-01-01 17:01:22 | Siyambalanduwa (Heda Oya) | 1.25 | 🟢 Normal | -0.022 |  |
| 2027-01-01 17:01:04 | Manampitiya (Mahaweli Ganga) | 2.63 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2027-01-01 17:01:02 | Thanthirimale (Malwathu Oya) | 1.20 | 🟢 Normal | -0.015 |  |
| 2027-01-01 17:00:47 | Moragaswewa (Deduru Oya) | 0.44 | 🟢 Normal | -0.012 |  |
| 2027-01-01 17:00:30 | Nawalapitiya (Mahaweli Ganga) | 0.94 | 🟢 Normal | 0.000 |  |
| 2027-01-01 17:00:26 | Nagalagam Street (Kelani Ganga) | 0.43 | 🟢 Normal | 0.033 | 🔺 Rising |

## Latest by Station

*⌛ = Latest measurement is older than **24 hours**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2027-01-01 17:00:26 | Nagalagam Street (Kelani Ganga) | 0.43 | 🟢 Normal | 0.033 | 🔺 Rising |
| 2027-01-01 17:03:47 | Rathnapura (Kalu Ganga) | 1.17 | 🟢 Normal | 0.032 | 🔺 Rising |
| 2027-01-01 17:01:04 | Manampitiya (Mahaweli Ganga) | 2.63 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2027-01-01 17:02:40 | Putupaula (Kalu Ganga) | 0.39 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2027-01-01 16:17:19 | Kithulgala (Kelani Ganga) | 1.45 | 🟢 Normal | 0.000 |  |
| 2027-01-01 17:00:30 | Nawalapitiya (Mahaweli Ganga) | 0.94 | 🟢 Normal | 0.000 |  |
| 2027-01-01 17:01:38 | Yaka Wewa (Ma Oya) | 0.58 | 🟢 Normal | 0.000 |  |
| 2027-01-01 17:03:11 | Giriulla (Maha Oya) | 1.09 | 🟢 Normal | 0.000 |  |
| 2027-01-01 17:04:15 | Horowpothana (Yan Oya) | 2.49 | 🟢 Normal | 0.000 |  |
| 2027-01-01 17:02:27 | Magura (Kalu Ganga) | 1.44 | 🟢 Normal | 0.000 |  |
| 2027-01-01 17:11:46 | Moraketiya (Walawe Ganga) | 1.00 | 🟢 Normal | 0.000 |  |
| 2027-01-01 17:02:58 | Katharagama (Menik Ganga) | 0.33 | 🟢 Normal | 0.000 |  |
| 2027-01-01 17:20:06 | Badalgama (Maha Oya) | 2.20 | 🟢 Normal | 0.000 |  |
| 2027-01-01 17:05:59 | Holombuwa (Kelani Ganga) | 0.42 | 🟢 Normal | 0.000 |  |
| 2027-01-01 17:22:24 | Peradeniya (Mahaweli Ganga) | 1.45 | 🟢 Normal | 0.000 |  |
| 2027-01-01 17:02:25 | Kuda Oya (Kirindi Oya) | 1.47 | 🟢 Normal | 0.000 |  |
| 2027-01-01 17:02:52 | Thanamalwila (Kirindi Oya) | 1.44 | 🟢 Normal | 0.000 |  |
| 2027-01-01 17:14:44 | Galgamuwa (Mee Oya) | 0.32 | 🟢 Normal | -0.009 |  |
| 2027-01-01 17:05:31 | Padiyathalawa (Maduru Oya) | 1.45 | 🟢 Normal | -0.009 |  |
| 2027-01-01 17:02:31 | Thalgahagoda (Nilwala Ganga) | 0.29 | 🟢 Normal | -0.010 |  |
| 2027-01-01 17:08:22 | Thawalama (Gin Ganga) | 1.49 | 🟢 Normal | -0.010 |  |
| 2027-01-01 17:03:10 | Ellagawa (Kalu Ganga) | 4.62 | 🟢 Normal | -0.011 |  |
| 2027-01-01 17:04:37 | Pitabeddara (Nilwala Ganga) | 0.76 | 🟢 Normal | -0.011 |  |
| 2027-01-01 17:02:14 | Glencourse (Kelani Ganga) | 9.10 | 🟢 Normal | -0.011 |  |
| 2027-01-01 17:00:47 | Moragaswewa (Deduru Oya) | 0.44 | 🟢 Normal | -0.012 |  |
| 2027-01-01 17:09:56 | Urawa (Nilwala Ganga) | 0.57 | 🟢 Normal | -0.014 |  |
| 2027-01-01 17:01:02 | Thanthirimale (Malwathu Oya) | 1.20 | 🟢 Normal | -0.015 |  |
| 2027-01-01 17:04:02 | Thaldena (Mahaweli Ganga) | 1.10 | 🟢 Normal | -0.019 |  |
| 2027-01-01 17:04:21 | Deraniyagala (Kelani Ganga) | 0.41 | 🟢 Normal | -0.019 |  |
| 2027-01-01 17:01:45 | Dunamale (Aththanagalu Oya) | 1.79 | 🟢 Normal | -0.020 |  |
| 2027-01-01 17:05:28 | Panadugama (Nilwala Ganga) | 2.87 | 🟢 Normal | -0.021 |  |
| 2027-01-01 17:01:22 | Siyambalanduwa (Heda Oya) | 1.25 | 🟢 Normal | -0.022 |  |
| 2027-01-01 17:02:53 | Norwood (Kelani Ganga) | 0.68 | 🟢 Normal | -0.024 |  |
| 2027-01-01 17:01:56 | Nakkala (Kumbukkan Oya) | 1.69 | 🟢 Normal | -0.029 |  |
| 2027-01-01 17:04:54 | Wellawaya (Kirindi Oya) | 1.24 | 🟢 Normal | -0.030 |  |
| 2027-01-01 17:02:45 | Kalawellawa (Millakanda) (Kalu Ganga) | 2.00 | 🟢 Normal | -0.030 |  |
| 2027-01-01 17:02:03 | Weraganthota (Mahaweli Ganga) | -0.68 | 🟢 Normal | -0.100 |  |
| 2027-01-01 17:22:25 | Baddegama (Gin Ganga) | 1.61 | 🟢 Normal | -0.250 |  |
| 2027-01-01 17:09:25 | Hanwella (Kelani Ganga) | 0.74 | 🟢 Normal | -2.927 |  |

## River Water Level Charts by Station

### Nagalagam Street (Kelani Ganga)

![Nagalagam Street](images/stations/nagalagam-street.png)

### Rathnapura (Kalu Ganga)

![Rathnapura](images/stations/rathnapura.png)

### Manampitiya (Mahaweli Ganga)

![Manampitiya](images/stations/manampitiya.png)

### Putupaula (Kalu Ganga)

![Putupaula](images/stations/putupaula.png)

### Kithulgala (Kelani Ganga)

![Kithulgala](images/stations/kithulgala.png)

### Nawalapitiya (Mahaweli Ganga)

![Nawalapitiya](images/stations/nawalapitiya.png)

### Yaka Wewa (Ma Oya)

![Yaka Wewa](images/stations/yaka-wewa.png)

### Giriulla (Maha Oya)

![Giriulla](images/stations/giriulla.png)

### Horowpothana (Yan Oya)

![Horowpothana](images/stations/horowpothana.png)

### Magura (Kalu Ganga)

![Magura](images/stations/magura.png)

### Moraketiya (Walawe Ganga)

![Moraketiya](images/stations/moraketiya.png)

### Katharagama (Menik Ganga)

![Katharagama](images/stations/katharagama.png)

### Badalgama (Maha Oya)

![Badalgama](images/stations/badalgama.png)

### Holombuwa (Kelani Ganga)

![Holombuwa](images/stations/holombuwa.png)

### Peradeniya (Mahaweli Ganga)

![Peradeniya](images/stations/peradeniya.png)

### Kuda Oya (Kirindi Oya)

![Kuda Oya](images/stations/kuda-oya.png)

### Thanamalwila (Kirindi Oya)

![Thanamalwila](images/stations/thanamalwila.png)

### Galgamuwa (Mee Oya)

![Galgamuwa](images/stations/galgamuwa.png)

### Padiyathalawa (Maduru Oya)

![Padiyathalawa](images/stations/padiyathalawa.png)

### Thalgahagoda (Nilwala Ganga)

![Thalgahagoda](images/stations/thalgahagoda.png)

### Thawalama (Gin Ganga)

![Thawalama](images/stations/thawalama.png)

### Ellagawa (Kalu Ganga)

![Ellagawa](images/stations/ellagawa.png)

### Pitabeddara (Nilwala Ganga)

![Pitabeddara](images/stations/pitabeddara.png)

### Glencourse (Kelani Ganga)

![Glencourse](images/stations/glencourse.png)

### Moragaswewa (Deduru Oya)

![Moragaswewa](images/stations/moragaswewa.png)

### Urawa (Nilwala Ganga)

![Urawa](images/stations/urawa.png)

### Thanthirimale (Malwathu Oya)

![Thanthirimale](images/stations/thanthirimale.png)

### Thaldena (Mahaweli Ganga)

![Thaldena](images/stations/thaldena.png)

### Deraniyagala (Kelani Ganga)

![Deraniyagala](images/stations/deraniyagala.png)

### Dunamale (Aththanagalu Oya)

![Dunamale](images/stations/dunamale.png)

### Panadugama (Nilwala Ganga)

![Panadugama](images/stations/panadugama.png)

### Siyambalanduwa (Heda Oya)

![Siyambalanduwa](images/stations/siyambalanduwa.png)

### Norwood (Kelani Ganga)

![Norwood](images/stations/norwood.png)

### Nakkala (Kumbukkan Oya)

![Nakkala](images/stations/nakkala.png)

### Wellawaya (Kirindi Oya)

![Wellawaya](images/stations/wellawaya.png)

### Kalawellawa (Millakanda) (Kalu Ganga)

![Kalawellawa (Millakanda)](images/stations/kalawellawa-(millakanda).png)

### Weraganthota (Mahaweli Ganga)

![Weraganthota](images/stations/weraganthota.png)

### Baddegama (Gin Ganga)

![Baddegama](images/stations/baddegama.png)

### Hanwella (Kelani Ganga)

![Hanwella](images/stations/hanwella.png)

![Maintainer](https://img.shields.io/badge/maintainer-nuuuwan-red)
![MadeWith](https://img.shields.io/badge/made_with-python-blue)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)