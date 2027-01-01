# lk_irrigation 🇱🇰

![Status: Live](https://img.shields.io/badge/status-live-brightgreen)
![LastUpdated](https://img.shields.io/badge/last_updated-2027--01--01_15:03:10-green)

Realtime Data about *River Water Levels* in Sri Lanka, from the [Irrigation Deptartment](https://www.irrigation.gov.lk)'s [Hydrology and Disaster Management](https://www.irrigation.gov.lk/web/index.php?option=com_content&view=article&id=27&Itemid=128&lang=en) Division.

- [Complete Dataset](data/rwlds) with **358,517 measurements** from **39** stations.
- [Scrape and load logic](src/lk_irrigation/rwld/RiverWaterLevelDataLoadMixin.py)
- [Original Data source](https://www.arcgis.com/apps/dashboards/2cffe83c9ff5497d97375498bdf3ff38)

🇱🇰 River water alerts: No active alerts.
Source: Sri Lanka Irrigation Department https://www.irrigation.gov.lk
Repo: https://github.com/nuuuwan/lk_irrigation
## River Water Level Map

![River Water Level Map](images/map.png)

## Latest measurements

*There were **18** measurements in the last **1 hour**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2027-01-01 15:03:10 | Kalawellawa (Millakanda) (Kalu Ganga) | 2.06 | 🟢 Normal | -0.030 |  |
| 2027-01-01 15:02:59 | Badalgama (Maha Oya) | 2.20 | 🟢 Normal | 0.000 |  |
| 2027-01-01 15:02:44 | Deraniyagala (Kelani Ganga) | 0.49 | 🟢 Normal | -0.010 |  |
| 2027-01-01 15:02:35 | Ellagawa (Kalu Ganga) | 4.64 | 🟢 Normal | -0.010 |  |
| 2027-01-01 15:02:28 | Glencourse (Kelani Ganga) | 9.00 | 🟢 Normal | 0.000 |  |
| 2027-01-01 15:02:19 | Moraketiya (Walawe Ganga) | 1.00 | 🟢 Normal | -0.100 |  |
| 2027-01-01 15:02:18 | Wellawaya (Kirindi Oya) | 1.27 | 🟢 Normal | -0.072 |  |
| 2027-01-01 15:02:14 | Nawalapitiya (Mahaweli Ganga) | 0.94 | 🟢 Normal | -0.010 |  |
| 2027-01-01 15:02:08 | Katharagama (Menik Ganga) | 0.33 | 🟢 Normal | 0.000 |  |
| 2027-01-01 15:02:08 | Kuda Oya (Kirindi Oya) | 1.47 | 🟢 Normal | -0.010 |  |
| 2027-01-01 15:01:58 | Moragaswewa (Deduru Oya) | 0.45 | 🟢 Normal | -0.010 |  |
| 2027-01-01 15:01:51 | Weraganthota (Mahaweli Ganga) | -0.36 | 🟢 Normal | -0.178 |  |
| 2027-01-01 15:01:44 | Thanthirimale (Malwathu Oya) | 1.22 | 🟢 Normal | -0.010 |  |
| 2027-01-01 15:01:26 | Thawalama (Gin Ganga) | 1.51 | 🟢 Normal | -0.011 |  |
| 2027-01-01 15:01:13 | Peradeniya (Mahaweli Ganga) | 1.48 | 🟢 Normal | -0.021 |  |
| 2027-01-01 15:00:42 | Magura (Kalu Ganga) | 1.45 | 🟢 Normal | 0.000 |  |
| 2027-01-01 15:00:07 | Nakkala (Kumbukkan Oya) | 1.76 | 🟢 Normal | -0.040 |  |
| 2027-01-01 14:55:47 | Yaka Wewa (Ma Oya) | 0.59 | 🟢 Normal | 0.000 |  |

## Latest by Station

*⌛ = Latest measurement is older than **24 hours**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2027-01-01 14:01:23 | Kithulgala (Kelani Ganga) | 1.45 | 🟢 Normal | 0.011 | 🔺 Rising |
| 2027-01-01 14:12:26 | Pitabeddara (Nilwala Ganga) | 0.77 | 🟢 Normal | 0.009 | 🔺 Rising |
| 2027-01-01 14:55:47 | Yaka Wewa (Ma Oya) | 0.59 | 🟢 Normal | 0.000 |  |
| 2027-01-01 14:04:10 | Giriulla (Maha Oya) | 1.09 | 🟢 Normal | 0.000 |  |
| 2027-01-01 14:08:10 | Horowpothana (Yan Oya) | 2.49 | 🟢 Normal | 0.000 |  |
| 2027-01-01 15:00:42 | Magura (Kalu Ganga) | 1.45 | 🟢 Normal | 0.000 |  |
| 2027-01-01 14:07:38 | Norwood (Kelani Ganga) | 0.70 | 🟢 Normal | 0.000 |  |
| 2027-01-01 14:07:27 | Padiyathalawa (Maduru Oya) | 1.45 | 🟢 Normal | 0.000 |  |
| 2027-01-01 14:11:03 | Nagalagam Street (Kelani Ganga) | 0.24 | 🟢 Normal | 0.000 |  |
| 2027-01-01 15:02:28 | Glencourse (Kelani Ganga) | 9.00 | 🟢 Normal | 0.000 |  |
| 2027-01-01 14:03:00 | Siyambalanduwa (Heda Oya) | 1.29 | 🟢 Normal | 0.000 |  |
| 2027-01-01 15:02:08 | Katharagama (Menik Ganga) | 0.33 | 🟢 Normal | 0.000 |  |
| 2027-01-01 15:02:59 | Badalgama (Maha Oya) | 2.20 | 🟢 Normal | 0.000 |  |
| 2027-01-01 14:07:23 | Holombuwa (Kelani Ganga) | 0.42 | 🟢 Normal | 0.000 |  |
| 2027-01-01 14:02:00 | Manampitiya (Mahaweli Ganga) | 2.60 | 🟢 Normal | 0.000 |  |
| 2027-01-01 14:21:16 | Urawa (Nilwala Ganga) | 0.58 | 🟢 Normal | 0.000 |  |
| 2027-01-01 14:03:45 | Thanamalwila (Kirindi Oya) | 1.46 | 🟢 Normal | 0.000 |  |
| 2027-01-01 15:01:44 | Thanthirimale (Malwathu Oya) | 1.22 | 🟢 Normal | -0.010 |  |
| 2027-01-01 15:02:44 | Deraniyagala (Kelani Ganga) | 0.49 | 🟢 Normal | -0.010 |  |
| 2027-01-01 15:02:08 | Kuda Oya (Kirindi Oya) | 1.47 | 🟢 Normal | -0.010 |  |
| 2027-01-01 15:02:14 | Nawalapitiya (Mahaweli Ganga) | 0.94 | 🟢 Normal | -0.010 |  |
| 2027-01-01 15:02:35 | Ellagawa (Kalu Ganga) | 4.64 | 🟢 Normal | -0.010 |  |
| 2027-01-01 15:01:58 | Moragaswewa (Deduru Oya) | 0.45 | 🟢 Normal | -0.010 |  |
| 2027-01-01 15:01:26 | Thawalama (Gin Ganga) | 1.51 | 🟢 Normal | -0.011 |  |
| 2027-01-01 14:03:45 | Galgamuwa (Mee Oya) | 0.33 | 🟢 Normal | -0.012 |  |
| 2027-01-01 14:05:42 | Dunamale (Aththanagalu Oya) | 1.83 | 🟢 Normal | -0.019 |  |
| 2027-01-01 14:04:15 | Thaldena (Mahaweli Ganga) | 1.17 | 🟢 Normal | -0.019 |  |
| 2027-01-01 14:01:25 | Thalgahagoda (Nilwala Ganga) | 0.34 | 🟢 Normal | -0.020 |  |
| 2027-01-01 15:01:13 | Peradeniya (Mahaweli Ganga) | 1.48 | 🟢 Normal | -0.021 |  |
| 2027-01-01 14:11:55 | Panadugama (Nilwala Ganga) | 2.94 | 🟢 Normal | -0.029 |  |
| 2027-01-01 15:03:10 | Kalawellawa (Millakanda) (Kalu Ganga) | 2.06 | 🟢 Normal | -0.030 |  |
| 2027-01-01 14:02:43 | Hanwella (Kelani Ganga) | 0.79 | 🟢 Normal | -0.030 |  |
| 2027-01-01 14:01:09 | Baddegama (Gin Ganga) | 1.69 | 🟢 Normal | -0.030 |  |
| 2027-01-01 14:15:39 | Putupaula (Kalu Ganga) | 0.31 | 🟢 Normal | -0.033 |  |
| 2027-01-01 15:00:07 | Nakkala (Kumbukkan Oya) | 1.76 | 🟢 Normal | -0.040 |  |
| 2027-01-01 14:06:49 | Rathnapura (Kalu Ganga) | 1.10 | 🟢 Normal | -0.061 |  |
| 2027-01-01 15:02:18 | Wellawaya (Kirindi Oya) | 1.27 | 🟢 Normal | -0.072 |  |
| 2027-01-01 15:02:19 | Moraketiya (Walawe Ganga) | 1.00 | 🟢 Normal | -0.100 |  |
| 2027-01-01 15:01:51 | Weraganthota (Mahaweli Ganga) | -0.36 | 🟢 Normal | -0.178 |  |

## River Water Level Charts by Station

### Kithulgala (Kelani Ganga)

![Kithulgala](images/stations/kithulgala.png)

### Pitabeddara (Nilwala Ganga)

![Pitabeddara](images/stations/pitabeddara.png)

### Yaka Wewa (Ma Oya)

![Yaka Wewa](images/stations/yaka-wewa.png)

### Giriulla (Maha Oya)

![Giriulla](images/stations/giriulla.png)

### Horowpothana (Yan Oya)

![Horowpothana](images/stations/horowpothana.png)

### Magura (Kalu Ganga)

![Magura](images/stations/magura.png)

### Norwood (Kelani Ganga)

![Norwood](images/stations/norwood.png)

### Padiyathalawa (Maduru Oya)

![Padiyathalawa](images/stations/padiyathalawa.png)

### Nagalagam Street (Kelani Ganga)

![Nagalagam Street](images/stations/nagalagam-street.png)

### Glencourse (Kelani Ganga)

![Glencourse](images/stations/glencourse.png)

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

### Thanamalwila (Kirindi Oya)

![Thanamalwila](images/stations/thanamalwila.png)

### Thanthirimale (Malwathu Oya)

![Thanthirimale](images/stations/thanthirimale.png)

### Deraniyagala (Kelani Ganga)

![Deraniyagala](images/stations/deraniyagala.png)

### Kuda Oya (Kirindi Oya)

![Kuda Oya](images/stations/kuda-oya.png)

### Nawalapitiya (Mahaweli Ganga)

![Nawalapitiya](images/stations/nawalapitiya.png)

### Ellagawa (Kalu Ganga)

![Ellagawa](images/stations/ellagawa.png)

### Moragaswewa (Deduru Oya)

![Moragaswewa](images/stations/moragaswewa.png)

### Thawalama (Gin Ganga)

![Thawalama](images/stations/thawalama.png)

### Galgamuwa (Mee Oya)

![Galgamuwa](images/stations/galgamuwa.png)

### Dunamale (Aththanagalu Oya)

![Dunamale](images/stations/dunamale.png)

### Thaldena (Mahaweli Ganga)

![Thaldena](images/stations/thaldena.png)

### Thalgahagoda (Nilwala Ganga)

![Thalgahagoda](images/stations/thalgahagoda.png)

### Peradeniya (Mahaweli Ganga)

![Peradeniya](images/stations/peradeniya.png)

### Panadugama (Nilwala Ganga)

![Panadugama](images/stations/panadugama.png)

### Kalawellawa (Millakanda) (Kalu Ganga)

![Kalawellawa (Millakanda)](images/stations/kalawellawa-(millakanda).png)

### Hanwella (Kelani Ganga)

![Hanwella](images/stations/hanwella.png)

### Baddegama (Gin Ganga)

![Baddegama](images/stations/baddegama.png)

### Putupaula (Kalu Ganga)

![Putupaula](images/stations/putupaula.png)

### Nakkala (Kumbukkan Oya)

![Nakkala](images/stations/nakkala.png)

### Rathnapura (Kalu Ganga)

![Rathnapura](images/stations/rathnapura.png)

### Wellawaya (Kirindi Oya)

![Wellawaya](images/stations/wellawaya.png)

### Moraketiya (Walawe Ganga)

![Moraketiya](images/stations/moraketiya.png)

### Weraganthota (Mahaweli Ganga)

![Weraganthota](images/stations/weraganthota.png)

![Maintainer](https://img.shields.io/badge/maintainer-nuuuwan-red)
![MadeWith](https://img.shields.io/badge/made_with-python-blue)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)