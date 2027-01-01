# lk_irrigation 🇱🇰

![Status: Live](https://img.shields.io/badge/status-live-brightgreen)
![LastUpdated](https://img.shields.io/badge/last_updated-2027--01--01_16:26:09-green)

Realtime Data about *River Water Levels* in Sri Lanka, from the [Irrigation Deptartment](https://www.irrigation.gov.lk)'s [Hydrology and Disaster Management](https://www.irrigation.gov.lk/web/index.php?option=com_content&view=article&id=27&Itemid=128&lang=en) Division.

- [Complete Dataset](data/rwlds) with **358,577 measurements** from **39** stations.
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
| 2027-01-01 16:26:09 | Urawa (Nilwala Ganga) | 0.58 | 🟢 Normal | 0.000 |  |
| 2027-01-01 16:21:34 | Thanthirimale (Malwathu Oya) | 1.21 | 🟢 Normal | -0.008 |  |
| 2027-01-01 16:17:19 | Kithulgala (Kelani Ganga) | 1.45 | 🟢 Normal | 0.000 |  |
| 2027-01-01 16:12:18 | Norwood (Kelani Ganga) | 0.70 | 🟢 Normal | 0.000 |  |
| 2027-01-01 16:11:33 | Yaka Wewa (Ma Oya) | 0.58 | 🟢 Normal | -0.009 |  |
| 2027-01-01 16:10:02 | Thawalama (Gin Ganga) | 1.50 | 🟢 Normal | -0.009 |  |
| 2027-01-01 16:09:49 | Peradeniya (Mahaweli Ganga) | 1.45 | 🟢 Normal | -0.026 |  |
| 2027-01-01 16:09:33 | Moragaswewa (Deduru Oya) | 0.45 | 🟢 Normal | 0.000 |  |
| 2027-01-01 16:08:17 | Pitabeddara (Nilwala Ganga) | 0.77 | 🟢 Normal | 0.000 |  |
| 2027-01-01 16:08:15 | Rathnapura (Kalu Ganga) | 1.14 | 🟢 Normal | 0.024 | 🔺 Rising |
| 2027-01-01 16:07:59 | Siyambalanduwa (Heda Oya) | 1.27 | 🟢 Normal | -0.010 |  |
| 2027-01-01 16:07:56 | Badalgama (Maha Oya) | 2.20 | 🟢 Normal | 0.000 |  |
| 2027-01-01 16:07:47 | Holombuwa (Kelani Ganga) | 0.42 | 🟢 Normal | 0.000 |  |
| 2027-01-01 16:07:01 | Glencourse (Kelani Ganga) | 9.11 | 🟢 Normal | 0.102 | 🔺 Rising |
| 2027-01-01 16:06:43 | Ellagawa (Kalu Ganga) | 4.63 | 🟢 Normal | -0.009 |  |
| 2027-01-01 16:05:37 | Nagalagam Street (Kelani Ganga) | 0.40 | 🟢 Normal | 0.072 | 🔺 Rising |
| 2027-01-01 16:04:31 | Thanamalwila (Kirindi Oya) | 1.44 | 🟢 Normal | -0.010 |  |
| 2027-01-01 16:04:26 | Wellawaya (Kirindi Oya) | 1.27 | 🟢 Normal | 0.000 |  |
| 2027-01-01 16:04:15 | Galgamuwa (Mee Oya) | 0.33 | 🟢 Normal | 0.000 |  |
| 2027-01-01 16:03:41 | Giriulla (Maha Oya) | 1.09 | 🟢 Normal | 0.000 |  |
| 2027-01-01 16:03:25 | Hanwella (Kelani Ganga) | 0.75 | 🟢 Normal | -0.020 |  |
| 2027-01-01 16:02:59 | Katharagama (Menik Ganga) | 0.33 | 🟢 Normal | 0.000 |  |
| 2027-01-01 16:02:59 | Nawalapitiya (Mahaweli Ganga) | 0.94 | 🟢 Normal | 0.000 |  |
| 2027-01-01 16:02:54 | Dunamale (Aththanagalu Oya) | 1.81 | 🟢 Normal | 0.000 |  |
| 2027-01-01 16:02:42 | Manampitiya (Mahaweli Ganga) | 2.62 | 🟢 Normal | 0.021 | 🔺 Rising |
| 2027-01-01 16:02:36 | Putupaula (Kalu Ganga) | 0.38 | 🟢 Normal | 0.000 |  |
| 2027-01-01 16:02:26 | Deraniyagala (Kelani Ganga) | 0.43 | 🟢 Normal | -0.060 |  |
| 2027-01-01 16:02:20 | Kalawellawa (Millakanda) (Kalu Ganga) | 2.03 | 🟢 Normal | -0.030 |  |
| 2027-01-01 16:02:17 | Moraketiya (Walawe Ganga) | 1.00 | 🟢 Normal | 0.000 |  |
| 2027-01-01 16:02:11 | Kuda Oya (Kirindi Oya) | 1.47 | 🟢 Normal | 0.000 |  |
| 2027-01-01 16:02:09 | Weraganthota (Mahaweli Ganga) | -0.58 | 🟢 Normal | -0.219 |  |
| 2027-01-01 16:02:06 | Padiyathalawa (Maduru Oya) | 1.46 | 🟢 Normal | -0.011 |  |
| 2027-01-01 16:01:53 | Thaldena (Mahaweli Ganga) | 1.12 | 🟢 Normal | -0.021 |  |
| 2027-01-01 16:01:50 | Magura (Kalu Ganga) | 1.44 | 🟢 Normal | -0.010 |  |
| 2027-01-01 16:01:46 | Horowpothana (Yan Oya) | 2.49 | 🟢 Normal | 0.000 |  |
| 2027-01-01 16:00:15 | Thalgahagoda (Nilwala Ganga) | 0.30 | 🟢 Normal | -0.011 |  |
| 2027-01-01 16:00:12 | Nakkala (Kumbukkan Oya) | 1.72 | 🟢 Normal | -0.040 |  |

## Latest by Station

*⌛ = Latest measurement is older than **24 hours**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2027-01-01 16:07:01 | Glencourse (Kelani Ganga) | 9.11 | 🟢 Normal | 0.102 | 🔺 Rising |
| 2027-01-01 16:05:37 | Nagalagam Street (Kelani Ganga) | 0.40 | 🟢 Normal | 0.072 | 🔺 Rising |
| 2027-01-01 16:08:15 | Rathnapura (Kalu Ganga) | 1.14 | 🟢 Normal | 0.024 | 🔺 Rising |
| 2027-01-01 16:02:42 | Manampitiya (Mahaweli Ganga) | 2.62 | 🟢 Normal | 0.021 | 🔺 Rising |
| 2027-01-01 16:17:19 | Kithulgala (Kelani Ganga) | 1.45 | 🟢 Normal | 0.000 |  |
| 2027-01-01 16:04:26 | Wellawaya (Kirindi Oya) | 1.27 | 🟢 Normal | 0.000 |  |
| 2027-01-01 16:09:33 | Moragaswewa (Deduru Oya) | 0.45 | 🟢 Normal | 0.000 |  |
| 2027-01-01 16:02:59 | Nawalapitiya (Mahaweli Ganga) | 0.94 | 🟢 Normal | 0.000 |  |
| 2027-01-01 16:03:41 | Giriulla (Maha Oya) | 1.09 | 🟢 Normal | 0.000 |  |
| 2027-01-01 16:01:46 | Horowpothana (Yan Oya) | 2.49 | 🟢 Normal | 0.000 |  |
| 2027-01-01 16:04:15 | Galgamuwa (Mee Oya) | 0.33 | 🟢 Normal | 0.000 |  |
| 2027-01-01 16:08:17 | Pitabeddara (Nilwala Ganga) | 0.77 | 🟢 Normal | 0.000 |  |
| 2027-01-01 16:12:18 | Norwood (Kelani Ganga) | 0.70 | 🟢 Normal | 0.000 |  |
| 2027-01-01 16:02:17 | Moraketiya (Walawe Ganga) | 1.00 | 🟢 Normal | 0.000 |  |
| 2027-01-01 16:02:54 | Dunamale (Aththanagalu Oya) | 1.81 | 🟢 Normal | 0.000 |  |
| 2027-01-01 16:02:59 | Katharagama (Menik Ganga) | 0.33 | 🟢 Normal | 0.000 |  |
| 2027-01-01 16:02:36 | Putupaula (Kalu Ganga) | 0.38 | 🟢 Normal | 0.000 |  |
| 2027-01-01 16:07:56 | Badalgama (Maha Oya) | 2.20 | 🟢 Normal | 0.000 |  |
| 2027-01-01 16:07:47 | Holombuwa (Kelani Ganga) | 0.42 | 🟢 Normal | 0.000 |  |
| 2027-01-01 16:26:09 | Urawa (Nilwala Ganga) | 0.58 | 🟢 Normal | 0.000 |  |
| 2027-01-01 16:02:11 | Kuda Oya (Kirindi Oya) | 1.47 | 🟢 Normal | 0.000 |  |
| 2027-01-01 16:21:34 | Thanthirimale (Malwathu Oya) | 1.21 | 🟢 Normal | -0.008 |  |
| 2027-01-01 16:10:02 | Thawalama (Gin Ganga) | 1.50 | 🟢 Normal | -0.009 |  |
| 2027-01-01 16:11:33 | Yaka Wewa (Ma Oya) | 0.58 | 🟢 Normal | -0.009 |  |
| 2027-01-01 16:06:43 | Ellagawa (Kalu Ganga) | 4.63 | 🟢 Normal | -0.009 |  |
| 2027-01-01 16:07:59 | Siyambalanduwa (Heda Oya) | 1.27 | 🟢 Normal | -0.010 |  |
| 2027-01-01 16:01:50 | Magura (Kalu Ganga) | 1.44 | 🟢 Normal | -0.010 |  |
| 2027-01-01 16:04:31 | Thanamalwila (Kirindi Oya) | 1.44 | 🟢 Normal | -0.010 |  |
| 2027-01-01 16:02:06 | Padiyathalawa (Maduru Oya) | 1.46 | 🟢 Normal | -0.011 |  |
| 2027-01-01 16:00:15 | Thalgahagoda (Nilwala Ganga) | 0.30 | 🟢 Normal | -0.011 |  |
| 2027-01-01 16:03:25 | Hanwella (Kelani Ganga) | 0.75 | 🟢 Normal | -0.020 |  |
| 2027-01-01 16:01:53 | Thaldena (Mahaweli Ganga) | 1.12 | 🟢 Normal | -0.021 |  |
| 2027-01-01 16:09:49 | Peradeniya (Mahaweli Ganga) | 1.45 | 🟢 Normal | -0.026 |  |
| 2027-01-01 15:13:19 | Panadugama (Nilwala Ganga) | 2.91 | 🟢 Normal | -0.029 |  |
| 2027-01-01 16:02:20 | Kalawellawa (Millakanda) (Kalu Ganga) | 2.03 | 🟢 Normal | -0.030 |  |
| 2027-01-01 16:00:12 | Nakkala (Kumbukkan Oya) | 1.72 | 🟢 Normal | -0.040 |  |
| 2027-01-01 16:02:26 | Deraniyagala (Kelani Ganga) | 0.43 | 🟢 Normal | -0.060 |  |
| 2027-01-01 16:02:09 | Weraganthota (Mahaweli Ganga) | -0.58 | 🟢 Normal | -0.219 |  |
| 2027-01-01 15:11:59 | Baddegama (Gin Ganga) | 1.66 | 🟢 Normal | -0.344 |  |

## River Water Level Charts by Station

### Glencourse (Kelani Ganga)

![Glencourse](images/stations/glencourse.png)

### Nagalagam Street (Kelani Ganga)

![Nagalagam Street](images/stations/nagalagam-street.png)

### Rathnapura (Kalu Ganga)

![Rathnapura](images/stations/rathnapura.png)

### Manampitiya (Mahaweli Ganga)

![Manampitiya](images/stations/manampitiya.png)

### Kithulgala (Kelani Ganga)

![Kithulgala](images/stations/kithulgala.png)

### Wellawaya (Kirindi Oya)

![Wellawaya](images/stations/wellawaya.png)

### Moragaswewa (Deduru Oya)

![Moragaswewa](images/stations/moragaswewa.png)

### Nawalapitiya (Mahaweli Ganga)

![Nawalapitiya](images/stations/nawalapitiya.png)

### Giriulla (Maha Oya)

![Giriulla](images/stations/giriulla.png)

### Horowpothana (Yan Oya)

![Horowpothana](images/stations/horowpothana.png)

### Galgamuwa (Mee Oya)

![Galgamuwa](images/stations/galgamuwa.png)

### Pitabeddara (Nilwala Ganga)

![Pitabeddara](images/stations/pitabeddara.png)

### Norwood (Kelani Ganga)

![Norwood](images/stations/norwood.png)

### Moraketiya (Walawe Ganga)

![Moraketiya](images/stations/moraketiya.png)

### Dunamale (Aththanagalu Oya)

![Dunamale](images/stations/dunamale.png)

### Katharagama (Menik Ganga)

![Katharagama](images/stations/katharagama.png)

### Putupaula (Kalu Ganga)

![Putupaula](images/stations/putupaula.png)

### Badalgama (Maha Oya)

![Badalgama](images/stations/badalgama.png)

### Holombuwa (Kelani Ganga)

![Holombuwa](images/stations/holombuwa.png)

### Urawa (Nilwala Ganga)

![Urawa](images/stations/urawa.png)

### Kuda Oya (Kirindi Oya)

![Kuda Oya](images/stations/kuda-oya.png)

### Thanthirimale (Malwathu Oya)

![Thanthirimale](images/stations/thanthirimale.png)

### Thawalama (Gin Ganga)

![Thawalama](images/stations/thawalama.png)

### Yaka Wewa (Ma Oya)

![Yaka Wewa](images/stations/yaka-wewa.png)

### Ellagawa (Kalu Ganga)

![Ellagawa](images/stations/ellagawa.png)

### Siyambalanduwa (Heda Oya)

![Siyambalanduwa](images/stations/siyambalanduwa.png)

### Magura (Kalu Ganga)

![Magura](images/stations/magura.png)

### Thanamalwila (Kirindi Oya)

![Thanamalwila](images/stations/thanamalwila.png)

### Padiyathalawa (Maduru Oya)

![Padiyathalawa](images/stations/padiyathalawa.png)

### Thalgahagoda (Nilwala Ganga)

![Thalgahagoda](images/stations/thalgahagoda.png)

### Hanwella (Kelani Ganga)

![Hanwella](images/stations/hanwella.png)

### Thaldena (Mahaweli Ganga)

![Thaldena](images/stations/thaldena.png)

### Peradeniya (Mahaweli Ganga)

![Peradeniya](images/stations/peradeniya.png)

### Panadugama (Nilwala Ganga)

![Panadugama](images/stations/panadugama.png)

### Kalawellawa (Millakanda) (Kalu Ganga)

![Kalawellawa (Millakanda)](images/stations/kalawellawa-(millakanda).png)

### Nakkala (Kumbukkan Oya)

![Nakkala](images/stations/nakkala.png)

### Deraniyagala (Kelani Ganga)

![Deraniyagala](images/stations/deraniyagala.png)

### Weraganthota (Mahaweli Ganga)

![Weraganthota](images/stations/weraganthota.png)

### Baddegama (Gin Ganga)

![Baddegama](images/stations/baddegama.png)

![Maintainer](https://img.shields.io/badge/maintainer-nuuuwan-red)
![MadeWith](https://img.shields.io/badge/made_with-python-blue)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)