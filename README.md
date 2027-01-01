# lk_irrigation 🇱🇰

![Status: Live](https://img.shields.io/badge/status-live-brightgreen)
![LastUpdated](https://img.shields.io/badge/last_updated-2027--01--01_13:14:09-green)

Realtime Data about *River Water Levels* in Sri Lanka, from the [Irrigation Deptartment](https://www.irrigation.gov.lk)'s [Hydrology and Disaster Management](https://www.irrigation.gov.lk/web/index.php?option=com_content&view=article&id=27&Itemid=128&lang=en) Division.

- [Complete Dataset](data/rwlds) with **358,460 measurements** from **39** stations.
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
| 2027-01-01 13:14:09 | Glencourse (Kelani Ganga) | 9.00 | 🟢 Normal | 0.008 | 🔺 Rising |
| 2027-01-01 13:13:22 | Galgamuwa (Mee Oya) | 0.34 | 🟢 Normal | 0.008 | 🔺 Rising |
| 2027-01-01 13:10:53 | Moraketiya (Walawe Ganga) | 1.20 | 🟢 Normal | -0.088 |  |
| 2027-01-01 13:09:55 | Panadugama (Nilwala Ganga) | 2.97 | 🟢 Normal | -0.010 |  |
| 2027-01-01 13:09:29 | Moragaswewa (Deduru Oya) | 0.46 | 🟢 Normal | -0.009 |  |
| 2027-01-01 13:08:11 | Peradeniya (Mahaweli Ganga) | 1.50 | 🟢 Normal | -0.091 |  |
| 2027-01-01 13:08:01 | Rathnapura (Kalu Ganga) | 1.16 | 🟢 Normal | -0.039 |  |
| 2027-01-01 13:07:23 | Katharagama (Menik Ganga) | 0.33 | 🟢 Normal | 0.000 |  |
| 2027-01-01 13:06:51 | Holombuwa (Kelani Ganga) | 0.42 | 🟢 Normal | 0.000 |  |
| 2027-01-01 13:06:26 | Norwood (Kelani Ganga) | 0.70 | 🟢 Normal | -0.010 |  |
| 2027-01-01 13:06:14 | Badalgama (Maha Oya) | 2.21 | 🟢 Normal | 0.000 |  |
| 2027-01-01 13:05:56 | Thanamalwila (Kirindi Oya) | 1.46 | 🟢 Normal | 0.000 |  |
| 2027-01-01 13:03:16 | Kalawellawa (Millakanda) (Kalu Ganga) | 2.12 | 🟢 Normal | -0.020 |  |
| 2027-01-01 13:03:05 | Nakkala (Kumbukkan Oya) | 1.86 | 🟢 Normal | -0.077 |  |
| 2027-01-01 13:03:04 | Giriulla (Maha Oya) | 1.09 | 🟢 Normal | 0.000 |  |
| 2027-01-01 13:02:59 | Hanwella (Kelani Ganga) | 0.82 | 🟢 Normal | -0.020 |  |
| 2027-01-01 13:02:58 | Nawalapitiya (Mahaweli Ganga) | 0.95 | 🟢 Normal | 0.000 |  |
| 2027-01-01 13:02:57 | Thawalama (Gin Ganga) | 1.53 | 🟢 Normal | -0.020 |  |
| 2027-01-01 13:02:52 | Pitabeddara (Nilwala Ganga) | 0.76 | 🟢 Normal | 0.000 |  |
| 2027-01-01 13:02:44 | Putupaula (Kalu Ganga) | 0.35 | 🟢 Normal | -0.049 |  |
| 2027-01-01 13:02:12 | Deraniyagala (Kelani Ganga) | 0.44 | 🟢 Normal | 0.031 | 🔺 Rising |
| 2027-01-01 13:02:03 | Baddegama (Gin Ganga) | 1.72 | 🟢 Normal | -0.040 |  |
| 2027-01-01 13:01:55 | Siyambalanduwa (Heda Oya) | 1.29 | 🟢 Normal | 0.000 |  |
| 2027-01-01 13:01:54 | Ellagawa (Kalu Ganga) | 4.66 | 🟢 Normal | -0.010 |  |
| 2027-01-01 13:01:47 | Urawa (Nilwala Ganga) | 0.58 | 🟢 Normal | 0.000 |  |
| 2027-01-01 13:01:46 | Wellawaya (Kirindi Oya) | 1.35 | 🟢 Normal | -0.010 |  |
| 2027-01-01 13:01:45 | Thalgahagoda (Nilwala Ganga) | 0.36 | 🟢 Normal | -0.033 |  |
| 2027-01-01 13:01:35 | Weraganthota (Mahaweli Ganga) | -0.16 | 🟢 Normal | 0.020 | 🔺 Rising |
| 2027-01-01 13:01:31 | Thanthirimale (Malwathu Oya) | 1.23 | 🟢 Normal | -0.015 |  |
| 2027-01-01 13:01:25 | Dunamale (Aththanagalu Oya) | 1.85 | 🟢 Normal | -0.010 |  |
| 2027-01-01 13:01:21 | Manampitiya (Mahaweli Ganga) | 2.60 | 🟢 Normal | 0.000 |  |
| 2027-01-01 13:01:14 | Thaldena (Mahaweli Ganga) | 1.19 | 🟢 Normal | -0.031 |  |
| 2027-01-01 13:01:10 | Kuda Oya (Kirindi Oya) | 1.48 | 🟢 Normal | 0.000 |  |
| 2027-01-01 13:01:03 | Magura (Kalu Ganga) | 1.46 | 🟢 Normal | -0.011 |  |
| 2027-01-01 13:00:42 | Padiyathalawa (Maduru Oya) | 1.45 | 🟢 Normal | 0.000 |  |
| 2027-01-01 13:00:11 | Nagalagam Street (Kelani Ganga) | 0.21 | 🟢 Normal | 0.000 |  |
| 2027-01-01 12:59:40 | Nawalapitiya (Mahaweli Ganga) | 0.95 | 🟢 Normal | 0.000 |  |

## Latest by Station

*⌛ = Latest measurement is older than **24 hours**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2027-01-01 12:08:45 | Kithulgala (Kelani Ganga) | 1.43 | 🟢 Normal | 0.128 | 🔺 Rising |
| 2027-01-01 13:02:12 | Deraniyagala (Kelani Ganga) | 0.44 | 🟢 Normal | 0.031 | 🔺 Rising |
| 2027-01-01 13:01:35 | Weraganthota (Mahaweli Ganga) | -0.16 | 🟢 Normal | 0.020 | 🔺 Rising |
| 2027-01-01 12:04:27 | Horowpothana (Yan Oya) | 2.49 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2027-01-01 13:13:22 | Galgamuwa (Mee Oya) | 0.34 | 🟢 Normal | 0.008 | 🔺 Rising |
| 2027-01-01 13:14:09 | Glencourse (Kelani Ganga) | 9.00 | 🟢 Normal | 0.008 | 🔺 Rising |
| 2027-01-01 13:02:58 | Nawalapitiya (Mahaweli Ganga) | 0.95 | 🟢 Normal | 0.000 |  |
| 2027-01-01 12:04:49 | Yaka Wewa (Ma Oya) | 0.59 | 🟢 Normal | 0.000 |  |
| 2027-01-01 13:03:04 | Giriulla (Maha Oya) | 1.09 | 🟢 Normal | 0.000 |  |
| 2027-01-01 13:02:52 | Pitabeddara (Nilwala Ganga) | 0.76 | 🟢 Normal | 0.000 |  |
| 2027-01-01 13:00:42 | Padiyathalawa (Maduru Oya) | 1.45 | 🟢 Normal | 0.000 |  |
| 2027-01-01 13:00:11 | Nagalagam Street (Kelani Ganga) | 0.21 | 🟢 Normal | 0.000 |  |
| 2027-01-01 13:01:55 | Siyambalanduwa (Heda Oya) | 1.29 | 🟢 Normal | 0.000 |  |
| 2027-01-01 13:07:23 | Katharagama (Menik Ganga) | 0.33 | 🟢 Normal | 0.000 |  |
| 2027-01-01 13:06:14 | Badalgama (Maha Oya) | 2.21 | 🟢 Normal | 0.000 |  |
| 2027-01-01 13:06:51 | Holombuwa (Kelani Ganga) | 0.42 | 🟢 Normal | 0.000 |  |
| 2027-01-01 13:01:21 | Manampitiya (Mahaweli Ganga) | 2.60 | 🟢 Normal | 0.000 |  |
| 2027-01-01 13:01:47 | Urawa (Nilwala Ganga) | 0.58 | 🟢 Normal | 0.000 |  |
| 2027-01-01 13:01:10 | Kuda Oya (Kirindi Oya) | 1.48 | 🟢 Normal | 0.000 |  |
| 2027-01-01 13:05:56 | Thanamalwila (Kirindi Oya) | 1.46 | 🟢 Normal | 0.000 |  |
| 2027-01-01 13:09:29 | Moragaswewa (Deduru Oya) | 0.46 | 🟢 Normal | -0.009 |  |
| 2027-01-01 13:01:54 | Ellagawa (Kalu Ganga) | 4.66 | 🟢 Normal | -0.010 |  |
| 2027-01-01 13:06:26 | Norwood (Kelani Ganga) | 0.70 | 🟢 Normal | -0.010 |  |
| 2027-01-01 13:01:46 | Wellawaya (Kirindi Oya) | 1.35 | 🟢 Normal | -0.010 |  |
| 2027-01-01 13:09:55 | Panadugama (Nilwala Ganga) | 2.97 | 🟢 Normal | -0.010 |  |
| 2027-01-01 13:01:25 | Dunamale (Aththanagalu Oya) | 1.85 | 🟢 Normal | -0.010 |  |
| 2027-01-01 13:01:03 | Magura (Kalu Ganga) | 1.46 | 🟢 Normal | -0.011 |  |
| 2027-01-01 13:01:31 | Thanthirimale (Malwathu Oya) | 1.23 | 🟢 Normal | -0.015 |  |
| 2027-01-01 13:03:16 | Kalawellawa (Millakanda) (Kalu Ganga) | 2.12 | 🟢 Normal | -0.020 |  |
| 2027-01-01 13:02:59 | Hanwella (Kelani Ganga) | 0.82 | 🟢 Normal | -0.020 |  |
| 2027-01-01 13:02:57 | Thawalama (Gin Ganga) | 1.53 | 🟢 Normal | -0.020 |  |
| 2027-01-01 13:01:14 | Thaldena (Mahaweli Ganga) | 1.19 | 🟢 Normal | -0.031 |  |
| 2027-01-01 13:01:45 | Thalgahagoda (Nilwala Ganga) | 0.36 | 🟢 Normal | -0.033 |  |
| 2027-01-01 13:08:01 | Rathnapura (Kalu Ganga) | 1.16 | 🟢 Normal | -0.039 |  |
| 2027-01-01 13:02:03 | Baddegama (Gin Ganga) | 1.72 | 🟢 Normal | -0.040 |  |
| 2027-01-01 13:02:44 | Putupaula (Kalu Ganga) | 0.35 | 🟢 Normal | -0.049 |  |
| 2027-01-01 13:03:05 | Nakkala (Kumbukkan Oya) | 1.86 | 🟢 Normal | -0.077 |  |
| 2027-01-01 13:10:53 | Moraketiya (Walawe Ganga) | 1.20 | 🟢 Normal | -0.088 |  |
| 2027-01-01 13:08:11 | Peradeniya (Mahaweli Ganga) | 1.50 | 🟢 Normal | -0.091 |  |

## River Water Level Charts by Station

### Kithulgala (Kelani Ganga)

![Kithulgala](images/stations/kithulgala.png)

### Deraniyagala (Kelani Ganga)

![Deraniyagala](images/stations/deraniyagala.png)

### Weraganthota (Mahaweli Ganga)

![Weraganthota](images/stations/weraganthota.png)

### Horowpothana (Yan Oya)

![Horowpothana](images/stations/horowpothana.png)

### Galgamuwa (Mee Oya)

![Galgamuwa](images/stations/galgamuwa.png)

### Glencourse (Kelani Ganga)

![Glencourse](images/stations/glencourse.png)

### Nawalapitiya (Mahaweli Ganga)

![Nawalapitiya](images/stations/nawalapitiya.png)

### Yaka Wewa (Ma Oya)

![Yaka Wewa](images/stations/yaka-wewa.png)

### Giriulla (Maha Oya)

![Giriulla](images/stations/giriulla.png)

### Pitabeddara (Nilwala Ganga)

![Pitabeddara](images/stations/pitabeddara.png)

### Padiyathalawa (Maduru Oya)

![Padiyathalawa](images/stations/padiyathalawa.png)

### Nagalagam Street (Kelani Ganga)

![Nagalagam Street](images/stations/nagalagam-street.png)

### Siyambalanduwa (Heda Oya)

![Siyambalanduwa](images/stations/siyambalanduwa.png)

### Katharagama (Menik Ganga)

![Katharagama](images/stations/katharagama.png)

### Badalgama (Maha Oya)

![Badalgama](images/stations/badalgama.png)

### Holombuwa (Kelani Ganga)

![Holombuwa](images/stations/holombuwa.png)

### Manampitiya (Mahaweli Ganga)

![Manampitiya](images/stations/manampitiya.png)

### Urawa (Nilwala Ganga)

![Urawa](images/stations/urawa.png)

### Kuda Oya (Kirindi Oya)

![Kuda Oya](images/stations/kuda-oya.png)

### Thanamalwila (Kirindi Oya)

![Thanamalwila](images/stations/thanamalwila.png)

### Moragaswewa (Deduru Oya)

![Moragaswewa](images/stations/moragaswewa.png)

### Ellagawa (Kalu Ganga)

![Ellagawa](images/stations/ellagawa.png)

### Norwood (Kelani Ganga)

![Norwood](images/stations/norwood.png)

### Wellawaya (Kirindi Oya)

![Wellawaya](images/stations/wellawaya.png)

### Panadugama (Nilwala Ganga)

![Panadugama](images/stations/panadugama.png)

### Dunamale (Aththanagalu Oya)

![Dunamale](images/stations/dunamale.png)

### Magura (Kalu Ganga)

![Magura](images/stations/magura.png)

### Thanthirimale (Malwathu Oya)

![Thanthirimale](images/stations/thanthirimale.png)

### Kalawellawa (Millakanda) (Kalu Ganga)

![Kalawellawa (Millakanda)](images/stations/kalawellawa-(millakanda).png)

### Hanwella (Kelani Ganga)

![Hanwella](images/stations/hanwella.png)

### Thawalama (Gin Ganga)

![Thawalama](images/stations/thawalama.png)

### Thaldena (Mahaweli Ganga)

![Thaldena](images/stations/thaldena.png)

### Thalgahagoda (Nilwala Ganga)

![Thalgahagoda](images/stations/thalgahagoda.png)

### Rathnapura (Kalu Ganga)

![Rathnapura](images/stations/rathnapura.png)

### Baddegama (Gin Ganga)

![Baddegama](images/stations/baddegama.png)

### Putupaula (Kalu Ganga)

![Putupaula](images/stations/putupaula.png)

### Nakkala (Kumbukkan Oya)

![Nakkala](images/stations/nakkala.png)

### Moraketiya (Walawe Ganga)

![Moraketiya](images/stations/moraketiya.png)

### Peradeniya (Mahaweli Ganga)

![Peradeniya](images/stations/peradeniya.png)

![Maintainer](https://img.shields.io/badge/maintainer-nuuuwan-red)
![MadeWith](https://img.shields.io/badge/made_with-python-blue)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)