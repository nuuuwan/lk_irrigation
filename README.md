# lk_irrigation 🇱🇰

![Status: Live](https://img.shields.io/badge/status-live-brightgreen)
![LastUpdated](https://img.shields.io/badge/last_updated-2027--01--01_10:29:55-green)

Realtime Data about *River Water Levels* in Sri Lanka, from the [Irrigation Deptartment](https://www.irrigation.gov.lk)'s [Hydrology and Disaster Management](https://www.irrigation.gov.lk/web/index.php?option=com_content&view=article&id=27&Itemid=128&lang=en) Division.

- [Complete Dataset](data/rwlds) with **358,347 measurements** from **39** stations.
- [Scrape and load logic](src/lk_irrigation/rwld/RiverWaterLevelDataLoadMixin.py)
- [Original Data source](https://www.arcgis.com/apps/dashboards/2cffe83c9ff5497d97375498bdf3ff38)

🇱🇰 River water alerts: No active alerts.
Source: Sri Lanka Irrigation Department https://www.irrigation.gov.lk
Repo: https://github.com/nuuuwan/lk_irrigation
## River Water Level Map

![River Water Level Map](images/map.png)

## Latest measurements

*There were **41** measurements in the last **1 hour**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2027-01-01 10:29:55 | Siyambalanduwa (Heda Oya) | 1.30 | 🟢 Normal | 0.000 |  |
| 2027-01-01 10:29:36 | Siyambalanduwa (Heda Oya) | 1.30 | 🟢 Normal | 0.000 |  |
| 2027-01-01 10:20:46 | Kuda Oya (Kirindi Oya) | 1.49 | 🟢 Normal | 0.000 |  |
| 2027-01-01 10:19:06 | Thanamalwila (Kirindi Oya) | 1.47 | 🟢 Normal | 0.000 |  |
| 2027-01-01 10:13:14 | Galgamuwa (Mee Oya) | 0.35 | 🟢 Normal | 0.000 |  |
| 2027-01-01 10:11:14 | Glencourse (Kelani Ganga) | 9.00 | 🟢 Normal | -0.134 |  |
| 2027-01-01 10:10:43 | Panadugama (Nilwala Ganga) | 2.98 | 🟢 Normal | 0.000 |  |
| 2027-01-01 10:09:26 | Rathnapura (Kalu Ganga) | 1.25 | 🟢 Normal | -0.019 |  |
| 2027-01-01 10:09:13 | Thalgahagoda (Nilwala Ganga) | 0.41 | 🟢 Normal | -0.009 |  |
| 2027-01-01 10:08:34 | Thawalama (Gin Ganga) | 1.66 | 🟢 Normal | -0.055 |  |
| 2027-01-01 10:08:28 | Norwood (Kelani Ganga) | 0.70 | 🟢 Normal | -0.009 |  |
| 2027-01-01 10:07:38 | Badalgama (Maha Oya) | 2.21 | 🟢 Normal | -0.010 |  |
| 2027-01-01 10:07:05 | Kithulgala (Kelani Ganga) | 1.17 | 🟢 Normal | -0.103 |  |
| 2027-01-01 10:06:51 | Dunamale (Aththanagalu Oya) | 1.88 | 🟢 Normal | -0.023 |  |
| 2027-01-01 10:06:26 | Baddegama (Gin Ganga) | 1.81 | 🟢 Normal | -0.009 |  |
| 2027-01-01 10:06:19 | Holombuwa (Kelani Ganga) | 0.42 | 🟢 Normal | 0.000 |  |
| 2027-01-01 10:05:33 | Moraketiya (Walawe Ganga) | 1.80 | 🟢 Normal | 0.000 |  |
| 2027-01-01 10:05:08 | Yaka Wewa (Ma Oya) | 0.59 | 🟢 Normal | 0.000 |  |
| 2027-01-01 10:04:49 | Pitabeddara (Nilwala Ganga) | 0.76 | 🟢 Normal | -0.020 |  |
| 2027-01-01 10:04:34 | Thanamalwila (Kirindi Oya) | 1.47 | 🟢 Normal | 0.000 |  |
| 2027-01-01 10:04:20 | Horowpothana (Yan Oya) | 2.46 | 🟢 Normal | 0.020 | 🔺 Rising |
| 2027-01-01 10:04:15 | Putupaula (Kalu Ganga) | 0.50 | 🟢 Normal | -0.022 |  |
| 2027-01-01 10:04:07 | Giriulla (Maha Oya) | 1.10 | 🟢 Normal | 0.000 |  |
| 2027-01-01 10:03:55 | Thaldena (Mahaweli Ganga) | 1.28 | 🟢 Normal | -0.051 |  |
| 2027-01-01 10:03:12 | Magura (Kalu Ganga) | 1.48 | 🟢 Normal | -0.010 |  |
| 2027-01-01 10:02:49 | Hanwella (Kelani Ganga) | 0.88 | 🟢 Normal | -0.020 |  |
| 2027-01-01 10:02:48 | Wellawaya (Kirindi Oya) | 1.38 | 🟢 Normal | -0.010 |  |
| 2027-01-01 10:02:45 | Urawa (Nilwala Ganga) | 0.58 | 🟢 Normal | 0.000 |  |
| 2027-01-01 10:02:36 | Nawalapitiya (Mahaweli Ganga) | 0.96 | 🟢 Normal | 0.000 |  |
| 2027-01-01 10:02:33 | Kalawellawa (Millakanda) (Kalu Ganga) | 2.21 | 🟢 Normal | -0.060 |  |
| 2027-01-01 10:02:28 | Moragaswewa (Deduru Oya) | 0.47 | 🟢 Normal | 0.000 |  |
| 2027-01-01 10:02:25 | Katharagama (Menik Ganga) | 0.33 | 🟢 Normal | 0.000 |  |
| 2027-01-01 10:02:25 | Deraniyagala (Kelani Ganga) | 0.43 | 🟢 Normal | 0.000 |  |
| 2027-01-01 10:02:23 | Peradeniya (Mahaweli Ganga) | 1.65 | 🟢 Normal | -0.030 |  |
| 2027-01-01 10:02:09 | Nakkala (Kumbukkan Oya) | 2.12 | 🟢 Normal | 0.092 | 🔺 Rising |
| 2027-01-01 10:02:07 | Nagalagam Street (Kelani Ganga) | 0.37 | 🟢 Normal | -0.030 |  |
| 2027-01-01 10:01:44 | Padiyathalawa (Maduru Oya) | 1.40 | 🟢 Normal | 0.023 | 🔺 Rising |
| 2027-01-01 10:01:25 | Thanthirimale (Malwathu Oya) | 1.25 | 🟢 Normal | 0.000 |  |
| 2027-01-01 10:01:24 | Weraganthota (Mahaweli Ganga) | -0.42 | 🟢 Normal | -0.101 |  |
| 2027-01-01 10:01:23 | Ellagawa (Kalu Ganga) | 4.69 | 🟢 Normal | -0.011 |  |
| 2027-01-01 10:01:19 | Manampitiya (Mahaweli Ganga) | 2.59 | 🟢 Normal | 0.010 | 🔺 Rising |

## Latest by Station

*⌛ = Latest measurement is older than **24 hours**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2027-01-01 10:02:09 | Nakkala (Kumbukkan Oya) | 2.12 | 🟢 Normal | 0.092 | 🔺 Rising |
| 2027-01-01 10:01:44 | Padiyathalawa (Maduru Oya) | 1.40 | 🟢 Normal | 0.023 | 🔺 Rising |
| 2027-01-01 10:04:20 | Horowpothana (Yan Oya) | 2.46 | 🟢 Normal | 0.020 | 🔺 Rising |
| 2027-01-01 10:01:19 | Manampitiya (Mahaweli Ganga) | 2.59 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2027-01-01 10:02:28 | Moragaswewa (Deduru Oya) | 0.47 | 🟢 Normal | 0.000 |  |
| 2027-01-01 10:02:36 | Nawalapitiya (Mahaweli Ganga) | 0.96 | 🟢 Normal | 0.000 |  |
| 2027-01-01 10:05:08 | Yaka Wewa (Ma Oya) | 0.59 | 🟢 Normal | 0.000 |  |
| 2027-01-01 10:04:07 | Giriulla (Maha Oya) | 1.10 | 🟢 Normal | 0.000 |  |
| 2027-01-01 10:13:14 | Galgamuwa (Mee Oya) | 0.35 | 🟢 Normal | 0.000 |  |
| 2027-01-01 10:02:25 | Deraniyagala (Kelani Ganga) | 0.43 | 🟢 Normal | 0.000 |  |
| 2027-01-01 10:10:43 | Panadugama (Nilwala Ganga) | 2.98 | 🟢 Normal | 0.000 |  |
| 2027-01-01 10:05:33 | Moraketiya (Walawe Ganga) | 1.80 | 🟢 Normal | 0.000 |  |
| 2027-01-01 10:29:55 | Siyambalanduwa (Heda Oya) | 1.30 | 🟢 Normal | 0.000 |  |
| 2027-01-01 10:02:25 | Katharagama (Menik Ganga) | 0.33 | 🟢 Normal | 0.000 |  |
| 2027-01-01 10:06:19 | Holombuwa (Kelani Ganga) | 0.42 | 🟢 Normal | 0.000 |  |
| 2027-01-01 10:01:25 | Thanthirimale (Malwathu Oya) | 1.25 | 🟢 Normal | 0.000 |  |
| 2027-01-01 10:02:45 | Urawa (Nilwala Ganga) | 0.58 | 🟢 Normal | 0.000 |  |
| 2027-01-01 10:20:46 | Kuda Oya (Kirindi Oya) | 1.49 | 🟢 Normal | 0.000 |  |
| 2027-01-01 10:19:06 | Thanamalwila (Kirindi Oya) | 1.47 | 🟢 Normal | 0.000 |  |
| 2027-01-01 10:09:13 | Thalgahagoda (Nilwala Ganga) | 0.41 | 🟢 Normal | -0.009 |  |
| 2027-01-01 10:08:28 | Norwood (Kelani Ganga) | 0.70 | 🟢 Normal | -0.009 |  |
| 2027-01-01 10:06:26 | Baddegama (Gin Ganga) | 1.81 | 🟢 Normal | -0.009 |  |
| 2027-01-01 10:07:38 | Badalgama (Maha Oya) | 2.21 | 🟢 Normal | -0.010 |  |
| 2027-01-01 10:03:12 | Magura (Kalu Ganga) | 1.48 | 🟢 Normal | -0.010 |  |
| 2027-01-01 10:02:48 | Wellawaya (Kirindi Oya) | 1.38 | 🟢 Normal | -0.010 |  |
| 2027-01-01 10:01:23 | Ellagawa (Kalu Ganga) | 4.69 | 🟢 Normal | -0.011 |  |
| 2027-01-01 10:09:26 | Rathnapura (Kalu Ganga) | 1.25 | 🟢 Normal | -0.019 |  |
| 2027-01-01 10:04:49 | Pitabeddara (Nilwala Ganga) | 0.76 | 🟢 Normal | -0.020 |  |
| 2027-01-01 10:02:49 | Hanwella (Kelani Ganga) | 0.88 | 🟢 Normal | -0.020 |  |
| 2027-01-01 10:04:15 | Putupaula (Kalu Ganga) | 0.50 | 🟢 Normal | -0.022 |  |
| 2027-01-01 10:06:51 | Dunamale (Aththanagalu Oya) | 1.88 | 🟢 Normal | -0.023 |  |
| 2027-01-01 10:02:23 | Peradeniya (Mahaweli Ganga) | 1.65 | 🟢 Normal | -0.030 |  |
| 2027-01-01 10:02:07 | Nagalagam Street (Kelani Ganga) | 0.37 | 🟢 Normal | -0.030 |  |
| 2027-01-01 10:03:55 | Thaldena (Mahaweli Ganga) | 1.28 | 🟢 Normal | -0.051 |  |
| 2027-01-01 10:08:34 | Thawalama (Gin Ganga) | 1.66 | 🟢 Normal | -0.055 |  |
| 2027-01-01 10:02:33 | Kalawellawa (Millakanda) (Kalu Ganga) | 2.21 | 🟢 Normal | -0.060 |  |
| 2027-01-01 10:01:24 | Weraganthota (Mahaweli Ganga) | -0.42 | 🟢 Normal | -0.101 |  |
| 2027-01-01 10:07:05 | Kithulgala (Kelani Ganga) | 1.17 | 🟢 Normal | -0.103 |  |
| 2027-01-01 10:11:14 | Glencourse (Kelani Ganga) | 9.00 | 🟢 Normal | -0.134 |  |

## River Water Level Charts by Station

### Nakkala (Kumbukkan Oya)

![Nakkala](images/stations/nakkala.png)

### Padiyathalawa (Maduru Oya)

![Padiyathalawa](images/stations/padiyathalawa.png)

### Horowpothana (Yan Oya)

![Horowpothana](images/stations/horowpothana.png)

### Manampitiya (Mahaweli Ganga)

![Manampitiya](images/stations/manampitiya.png)

### Moragaswewa (Deduru Oya)

![Moragaswewa](images/stations/moragaswewa.png)

### Nawalapitiya (Mahaweli Ganga)

![Nawalapitiya](images/stations/nawalapitiya.png)

### Yaka Wewa (Ma Oya)

![Yaka Wewa](images/stations/yaka-wewa.png)

### Giriulla (Maha Oya)

![Giriulla](images/stations/giriulla.png)

### Galgamuwa (Mee Oya)

![Galgamuwa](images/stations/galgamuwa.png)

### Deraniyagala (Kelani Ganga)

![Deraniyagala](images/stations/deraniyagala.png)

### Panadugama (Nilwala Ganga)

![Panadugama](images/stations/panadugama.png)

### Moraketiya (Walawe Ganga)

![Moraketiya](images/stations/moraketiya.png)

### Siyambalanduwa (Heda Oya)

![Siyambalanduwa](images/stations/siyambalanduwa.png)

### Katharagama (Menik Ganga)

![Katharagama](images/stations/katharagama.png)

### Holombuwa (Kelani Ganga)

![Holombuwa](images/stations/holombuwa.png)

### Thanthirimale (Malwathu Oya)

![Thanthirimale](images/stations/thanthirimale.png)

### Urawa (Nilwala Ganga)

![Urawa](images/stations/urawa.png)

### Kuda Oya (Kirindi Oya)

![Kuda Oya](images/stations/kuda-oya.png)

### Thanamalwila (Kirindi Oya)

![Thanamalwila](images/stations/thanamalwila.png)

### Thalgahagoda (Nilwala Ganga)

![Thalgahagoda](images/stations/thalgahagoda.png)

### Norwood (Kelani Ganga)

![Norwood](images/stations/norwood.png)

### Baddegama (Gin Ganga)

![Baddegama](images/stations/baddegama.png)

### Badalgama (Maha Oya)

![Badalgama](images/stations/badalgama.png)

### Magura (Kalu Ganga)

![Magura](images/stations/magura.png)

### Wellawaya (Kirindi Oya)

![Wellawaya](images/stations/wellawaya.png)

### Ellagawa (Kalu Ganga)

![Ellagawa](images/stations/ellagawa.png)

### Rathnapura (Kalu Ganga)

![Rathnapura](images/stations/rathnapura.png)

### Pitabeddara (Nilwala Ganga)

![Pitabeddara](images/stations/pitabeddara.png)

### Hanwella (Kelani Ganga)

![Hanwella](images/stations/hanwella.png)

### Putupaula (Kalu Ganga)

![Putupaula](images/stations/putupaula.png)

### Dunamale (Aththanagalu Oya)

![Dunamale](images/stations/dunamale.png)

### Peradeniya (Mahaweli Ganga)

![Peradeniya](images/stations/peradeniya.png)

### Nagalagam Street (Kelani Ganga)

![Nagalagam Street](images/stations/nagalagam-street.png)

### Thaldena (Mahaweli Ganga)

![Thaldena](images/stations/thaldena.png)

### Thawalama (Gin Ganga)

![Thawalama](images/stations/thawalama.png)

### Kalawellawa (Millakanda) (Kalu Ganga)

![Kalawellawa (Millakanda)](images/stations/kalawellawa-(millakanda).png)

### Weraganthota (Mahaweli Ganga)

![Weraganthota](images/stations/weraganthota.png)

### Kithulgala (Kelani Ganga)

![Kithulgala](images/stations/kithulgala.png)

### Glencourse (Kelani Ganga)

![Glencourse](images/stations/glencourse.png)

![Maintainer](https://img.shields.io/badge/maintainer-nuuuwan-red)
![MadeWith](https://img.shields.io/badge/made_with-python-blue)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)