# lk_irrigation 🇱🇰

![Status: Live](https://img.shields.io/badge/status-live-brightgreen)
![LastUpdated](https://img.shields.io/badge/last_updated-2027--01--01_18:21:48-green)

Realtime Data about *River Water Levels* in Sri Lanka, from the [Irrigation Deptartment](https://www.irrigation.gov.lk)'s [Hydrology and Disaster Management](https://www.irrigation.gov.lk/web/index.php?option=com_content&view=article&id=27&Itemid=128&lang=en) Division.

- [Complete Dataset](data/rwlds) with **358,654 measurements** from **39** stations.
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
| 2027-01-01 18:21:48 | Holombuwa (Kelani Ganga) | 0.42 | 🟢 Normal | 0.000 |  |
| 2027-01-01 18:08:03 | Moraketiya (Walawe Ganga) | 0.99 | 🟢 Normal | -0.011 |  |
| 2027-01-01 18:07:55 | Urawa (Nilwala Ganga) | 0.57 | 🟢 Normal | 0.000 |  |
| 2027-01-01 18:06:37 | Panadugama (Nilwala Ganga) | 2.86 | 🟢 Normal | -0.010 |  |
| 2027-01-01 18:06:28 | Pitabeddara (Nilwala Ganga) | 0.76 | 🟢 Normal | 0.000 |  |
| 2027-01-01 18:06:25 | Nagalagam Street (Kelani Ganga) | 0.46 | 🟢 Normal | 0.028 | 🔺 Rising |
| 2027-01-01 18:05:44 | Thaldena (Mahaweli Ganga) | 1.09 | 🟢 Normal | -0.010 |  |
| 2027-01-01 18:04:57 | Rathnapura (Kalu Ganga) | 1.19 | 🟢 Normal | 0.020 | 🔺 Rising |
| 2027-01-01 18:04:40 | Norwood (Kelani Ganga) | 0.68 | 🟢 Normal | 0.000 |  |
| 2027-01-01 18:04:26 | Katharagama (Menik Ganga) | 0.33 | 🟢 Normal | 0.000 |  |
| 2027-01-01 18:04:19 | Thanamalwila (Kirindi Oya) | 1.42 | 🟢 Normal | -0.020 |  |
| 2027-01-01 18:04:18 | Glencourse (Kelani Ganga) | 9.00 | 🟢 Normal | -0.097 |  |
| 2027-01-01 18:04:02 | Siyambalanduwa (Heda Oya) | 1.23 | 🟢 Normal | -0.019 |  |
| 2027-01-01 18:03:47 | Horowpothana (Yan Oya) | 2.49 | 🟢 Normal | 0.000 |  |
| 2027-01-01 18:03:34 | Thawalama (Gin Ganga) | 1.48 | 🟢 Normal | -0.011 |  |
| 2027-01-01 18:03:25 | Manampitiya (Mahaweli Ganga) | 2.63 | 🟢 Normal | 0.000 |  |
| 2027-01-01 18:03:19 | Kuda Oya (Kirindi Oya) | 1.47 | 🟢 Normal | 0.000 |  |
| 2027-01-01 18:03:19 | Moragaswewa (Deduru Oya) | 0.42 | 🟢 Normal | -0.019 |  |
| 2027-01-01 18:03:14 | Hanwella (Kelani Ganga) | 0.75 | 🟢 Normal | 0.011 | 🔺 Rising |
| 2027-01-01 18:03:06 | Dunamale (Aththanagalu Oya) | 1.76 | 🟢 Normal | -0.029 |  |
| 2027-01-01 18:02:50 | Deraniyagala (Kelani Ganga) | 0.41 | 🟢 Normal | 0.000 |  |
| 2027-01-01 18:02:45 | Weraganthota (Mahaweli Ganga) | -0.48 | 🟢 Normal | 0.198 | 🔺 Rising |
| 2027-01-01 18:02:44 | Padiyathalawa (Maduru Oya) | 1.42 | 🟢 Normal | -0.031 |  |
| 2027-01-01 18:02:43 | Badalgama (Maha Oya) | 2.19 | 🟢 Normal | -0.014 |  |
| 2027-01-01 18:02:29 | Kalawellawa (Millakanda) (Kalu Ganga) | 1.98 | 🟢 Normal | -0.020 |  |
| 2027-01-01 18:02:26 | Ellagawa (Kalu Ganga) | 4.61 | 🟢 Normal | -0.010 |  |
| 2027-01-01 18:02:11 | Giriulla (Maha Oya) | 1.09 | 🟢 Normal | 0.000 |  |
| 2027-01-01 18:01:57 | Kithulgala (Kelani Ganga) | 1.74 | 🟢 Normal | 0.166 | 🔺 Rising |
| 2027-01-01 18:01:54 | Peradeniya (Mahaweli Ganga) | 1.50 | 🟢 Normal | 0.076 | 🔺 Rising |
| 2027-01-01 18:01:29 | Yaka Wewa (Ma Oya) | 0.58 | 🟢 Normal | 0.000 |  |
| 2027-01-01 18:01:00 | Nawalapitiya (Mahaweli Ganga) | 0.94 | 🟢 Normal | 0.000 |  |
| 2027-01-01 18:00:58 | Putupaula (Kalu Ganga) | 0.40 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2027-01-01 18:00:43 | Nakkala (Kumbukkan Oya) | 1.67 | 🟢 Normal | -0.020 |  |
| 2027-01-01 18:00:34 | Magura (Kalu Ganga) | 1.44 | 🟢 Normal | 0.000 |  |
| 2027-01-01 18:00:17 | Wellawaya (Kirindi Oya) | 1.25 | 🟢 Normal | 0.011 | 🔺 Rising |
| 2027-01-01 18:00:10 | Galgamuwa (Mee Oya) | 0.32 | 🟢 Normal | 0.000 |  |
| 2027-01-01 18:00:07 | Thanthirimale (Malwathu Oya) | 1.19 | 🟢 Normal | -0.010 |  |

## Latest by Station

*⌛ = Latest measurement is older than **24 hours**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2027-01-01 18:02:45 | Weraganthota (Mahaweli Ganga) | -0.48 | 🟢 Normal | 0.198 | 🔺 Rising |
| 2027-01-01 18:01:57 | Kithulgala (Kelani Ganga) | 1.74 | 🟢 Normal | 0.166 | 🔺 Rising |
| 2027-01-01 18:01:54 | Peradeniya (Mahaweli Ganga) | 1.50 | 🟢 Normal | 0.076 | 🔺 Rising |
| 2027-01-01 18:06:25 | Nagalagam Street (Kelani Ganga) | 0.46 | 🟢 Normal | 0.028 | 🔺 Rising |
| 2027-01-01 18:04:57 | Rathnapura (Kalu Ganga) | 1.19 | 🟢 Normal | 0.020 | 🔺 Rising |
| 2027-01-01 18:03:14 | Hanwella (Kelani Ganga) | 0.75 | 🟢 Normal | 0.011 | 🔺 Rising |
| 2027-01-01 18:00:17 | Wellawaya (Kirindi Oya) | 1.25 | 🟢 Normal | 0.011 | 🔺 Rising |
| 2027-01-01 18:00:58 | Putupaula (Kalu Ganga) | 0.40 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2027-01-01 18:01:00 | Nawalapitiya (Mahaweli Ganga) | 0.94 | 🟢 Normal | 0.000 |  |
| 2027-01-01 18:01:29 | Yaka Wewa (Ma Oya) | 0.58 | 🟢 Normal | 0.000 |  |
| 2027-01-01 18:02:11 | Giriulla (Maha Oya) | 1.09 | 🟢 Normal | 0.000 |  |
| 2027-01-01 18:03:47 | Horowpothana (Yan Oya) | 2.49 | 🟢 Normal | 0.000 |  |
| 2027-01-01 18:00:10 | Galgamuwa (Mee Oya) | 0.32 | 🟢 Normal | 0.000 |  |
| 2027-01-01 18:00:34 | Magura (Kalu Ganga) | 1.44 | 🟢 Normal | 0.000 |  |
| 2027-01-01 18:06:28 | Pitabeddara (Nilwala Ganga) | 0.76 | 🟢 Normal | 0.000 |  |
| 2027-01-01 18:04:40 | Norwood (Kelani Ganga) | 0.68 | 🟢 Normal | 0.000 |  |
| 2027-01-01 18:02:50 | Deraniyagala (Kelani Ganga) | 0.41 | 🟢 Normal | 0.000 |  |
| 2027-01-01 18:04:26 | Katharagama (Menik Ganga) | 0.33 | 🟢 Normal | 0.000 |  |
| 2027-01-01 18:21:48 | Holombuwa (Kelani Ganga) | 0.42 | 🟢 Normal | 0.000 |  |
| 2027-01-01 18:03:25 | Manampitiya (Mahaweli Ganga) | 2.63 | 🟢 Normal | 0.000 |  |
| 2027-01-01 18:07:55 | Urawa (Nilwala Ganga) | 0.57 | 🟢 Normal | 0.000 |  |
| 2027-01-01 18:03:19 | Kuda Oya (Kirindi Oya) | 1.47 | 🟢 Normal | 0.000 |  |
| 2027-01-01 17:02:31 | Thalgahagoda (Nilwala Ganga) | 0.29 | 🟢 Normal | -0.010 |  |
| 2027-01-01 18:05:44 | Thaldena (Mahaweli Ganga) | 1.09 | 🟢 Normal | -0.010 |  |
| 2027-01-01 18:06:37 | Panadugama (Nilwala Ganga) | 2.86 | 🟢 Normal | -0.010 |  |
| 2027-01-01 18:02:26 | Ellagawa (Kalu Ganga) | 4.61 | 🟢 Normal | -0.010 |  |
| 2027-01-01 18:00:07 | Thanthirimale (Malwathu Oya) | 1.19 | 🟢 Normal | -0.010 |  |
| 2027-01-01 18:08:03 | Moraketiya (Walawe Ganga) | 0.99 | 🟢 Normal | -0.011 |  |
| 2027-01-01 18:03:34 | Thawalama (Gin Ganga) | 1.48 | 🟢 Normal | -0.011 |  |
| 2027-01-01 18:02:43 | Badalgama (Maha Oya) | 2.19 | 🟢 Normal | -0.014 |  |
| 2027-01-01 18:04:02 | Siyambalanduwa (Heda Oya) | 1.23 | 🟢 Normal | -0.019 |  |
| 2027-01-01 18:03:19 | Moragaswewa (Deduru Oya) | 0.42 | 🟢 Normal | -0.019 |  |
| 2027-01-01 18:04:19 | Thanamalwila (Kirindi Oya) | 1.42 | 🟢 Normal | -0.020 |  |
| 2027-01-01 18:02:29 | Kalawellawa (Millakanda) (Kalu Ganga) | 1.98 | 🟢 Normal | -0.020 |  |
| 2027-01-01 18:00:43 | Nakkala (Kumbukkan Oya) | 1.67 | 🟢 Normal | -0.020 |  |
| 2027-01-01 18:03:06 | Dunamale (Aththanagalu Oya) | 1.76 | 🟢 Normal | -0.029 |  |
| 2027-01-01 18:02:44 | Padiyathalawa (Maduru Oya) | 1.42 | 🟢 Normal | -0.031 |  |
| 2027-01-01 18:04:18 | Glencourse (Kelani Ganga) | 9.00 | 🟢 Normal | -0.097 |  |
| 2027-01-01 17:22:25 | Baddegama (Gin Ganga) | 1.61 | 🟢 Normal | -0.250 |  |

## River Water Level Charts by Station

### Weraganthota (Mahaweli Ganga)

![Weraganthota](images/stations/weraganthota.png)

### Kithulgala (Kelani Ganga)

![Kithulgala](images/stations/kithulgala.png)

### Peradeniya (Mahaweli Ganga)

![Peradeniya](images/stations/peradeniya.png)

### Nagalagam Street (Kelani Ganga)

![Nagalagam Street](images/stations/nagalagam-street.png)

### Rathnapura (Kalu Ganga)

![Rathnapura](images/stations/rathnapura.png)

### Hanwella (Kelani Ganga)

![Hanwella](images/stations/hanwella.png)

### Wellawaya (Kirindi Oya)

![Wellawaya](images/stations/wellawaya.png)

### Putupaula (Kalu Ganga)

![Putupaula](images/stations/putupaula.png)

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

### Magura (Kalu Ganga)

![Magura](images/stations/magura.png)

### Pitabeddara (Nilwala Ganga)

![Pitabeddara](images/stations/pitabeddara.png)

### Norwood (Kelani Ganga)

![Norwood](images/stations/norwood.png)

### Deraniyagala (Kelani Ganga)

![Deraniyagala](images/stations/deraniyagala.png)

### Katharagama (Menik Ganga)

![Katharagama](images/stations/katharagama.png)

### Holombuwa (Kelani Ganga)

![Holombuwa](images/stations/holombuwa.png)

### Manampitiya (Mahaweli Ganga)

![Manampitiya](images/stations/manampitiya.png)

### Urawa (Nilwala Ganga)

![Urawa](images/stations/urawa.png)

### Kuda Oya (Kirindi Oya)

![Kuda Oya](images/stations/kuda-oya.png)

### Thalgahagoda (Nilwala Ganga)

![Thalgahagoda](images/stations/thalgahagoda.png)

### Thaldena (Mahaweli Ganga)

![Thaldena](images/stations/thaldena.png)

### Panadugama (Nilwala Ganga)

![Panadugama](images/stations/panadugama.png)

### Ellagawa (Kalu Ganga)

![Ellagawa](images/stations/ellagawa.png)

### Thanthirimale (Malwathu Oya)

![Thanthirimale](images/stations/thanthirimale.png)

### Moraketiya (Walawe Ganga)

![Moraketiya](images/stations/moraketiya.png)

### Thawalama (Gin Ganga)

![Thawalama](images/stations/thawalama.png)

### Badalgama (Maha Oya)

![Badalgama](images/stations/badalgama.png)

### Siyambalanduwa (Heda Oya)

![Siyambalanduwa](images/stations/siyambalanduwa.png)

### Moragaswewa (Deduru Oya)

![Moragaswewa](images/stations/moragaswewa.png)

### Thanamalwila (Kirindi Oya)

![Thanamalwila](images/stations/thanamalwila.png)

### Kalawellawa (Millakanda) (Kalu Ganga)

![Kalawellawa (Millakanda)](images/stations/kalawellawa-(millakanda).png)

### Nakkala (Kumbukkan Oya)

![Nakkala](images/stations/nakkala.png)

### Dunamale (Aththanagalu Oya)

![Dunamale](images/stations/dunamale.png)

### Padiyathalawa (Maduru Oya)

![Padiyathalawa](images/stations/padiyathalawa.png)

### Glencourse (Kelani Ganga)

![Glencourse](images/stations/glencourse.png)

### Baddegama (Gin Ganga)

![Baddegama](images/stations/baddegama.png)

![Maintainer](https://img.shields.io/badge/maintainer-nuuuwan-red)
![MadeWith](https://img.shields.io/badge/made_with-python-blue)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)