# lk_irrigation 🇱🇰

![Status: Live](https://img.shields.io/badge/status-live-brightgreen)
![LastUpdated](https://img.shields.io/badge/last_updated-2027--01--02_14:22:02-green)

Realtime Data about *River Water Levels* in Sri Lanka, from the [Irrigation Deptartment](https://www.irrigation.gov.lk)'s [Hydrology and Disaster Management](https://www.irrigation.gov.lk/web/index.php?option=com_content&view=article&id=27&Itemid=128&lang=en) Division.

- [Complete Dataset](data/rwlds) with **359,392 measurements** from **39** stations.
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
| 2027-01-02 14:22:02 | Siyambalanduwa (Heda Oya) | 1.12 | 🟢 Normal | -0.007 |  |
| 2027-01-02 14:21:42 | Dunamale (Aththanagalu Oya) | 1.28 | 🟢 Normal | 0.000 |  |
| 2027-01-02 14:14:15 | Urawa (Nilwala Ganga) | 0.55 | 🟢 Normal | 0.000 |  |
| 2027-01-02 14:12:49 | Padiyathalawa (Maduru Oya) | 1.14 | 🟢 Normal | -0.009 |  |
| 2027-01-02 14:09:45 | Thaldena (Mahaweli Ganga) | 0.96 | 🟢 Normal | -0.017 |  |
| 2027-01-02 14:08:37 | Magura (Kalu Ganga) | 1.47 | 🟢 Normal | -0.021 |  |
| 2027-01-02 14:06:52 | Norwood (Kelani Ganga) | 0.67 | 🟢 Normal | 0.000 |  |
| 2027-01-02 14:06:40 | Peradeniya (Mahaweli Ganga) | 1.58 | 🟢 Normal | -0.010 |  |
| 2027-01-02 14:05:38 | Galgamuwa (Mee Oya) | 0.29 | 🟢 Normal | 0.000 |  |
| 2027-01-02 14:04:57 | Glencourse (Kelani Ganga) | 8.90 | 🟢 Normal | -0.010 |  |
| 2027-01-02 14:04:55 | Rathnapura (Kalu Ganga) | 0.95 | 🟢 Normal | 0.011 | 🔺 Rising |
| 2027-01-02 14:04:40 | Katharagama (Menik Ganga) | 0.57 | 🟢 Normal | 0.000 |  |
| 2027-01-02 14:04:17 | Nagalagam Street (Kelani Ganga) | 0.21 | 🟢 Normal | 0.032 | 🔺 Rising |
| 2027-01-02 14:04:14 | Holombuwa (Kelani Ganga) | 0.43 | 🟢 Normal | 0.000 |  |
| 2027-01-02 14:04:05 | Pitabeddara (Nilwala Ganga) | 0.70 | 🟢 Normal | 0.000 |  |
| 2027-01-02 14:04:04 | Wellawaya (Kirindi Oya) | 1.26 | 🟢 Normal | -0.010 |  |
| 2027-01-02 14:03:53 | Moraketiya (Walawe Ganga) | 1.01 | 🟢 Normal | 0.000 |  |
| 2027-01-02 14:03:50 | Moragaswewa (Deduru Oya) | 0.35 | 🟢 Normal | 0.000 |  |
| 2027-01-02 14:03:44 | Panadugama (Nilwala Ganga) | 2.60 | 🟢 Normal | 0.000 |  |
| 2027-01-02 14:03:41 | Thalgahagoda (Nilwala Ganga) | 0.28 | 🟢 Normal | 0.000 |  |
| 2027-01-02 14:03:41 | Putupaula (Kalu Ganga) | 0.35 | 🟢 Normal | -0.039 |  |
| 2027-01-02 14:03:39 | Horowpothana (Yan Oya) | 2.40 | 🟢 Normal | -0.010 |  |
| 2027-01-02 14:02:46 | Giriulla (Maha Oya) | 1.05 | 🟢 Normal | -0.011 |  |
| 2027-01-02 14:02:46 | Baddegama (Gin Ganga) | 1.09 | 🟢 Normal | -0.019 |  |
| 2027-01-02 14:02:44 | Thawalama (Gin Ganga) | 1.42 | 🟢 Normal | -0.026 |  |
| 2027-01-02 14:02:42 | Deraniyagala (Kelani Ganga) | 0.38 | 🟢 Normal | -0.011 |  |
| 2027-01-02 14:02:21 | Badalgama (Maha Oya) | 2.15 | 🟢 Normal | -0.012 |  |
| 2027-01-02 14:02:18 | Kuda Oya (Kirindi Oya) | 1.41 | 🟢 Normal | 0.000 |  |
| 2027-01-02 14:02:18 | Kithulgala (Kelani Ganga) | 1.43 | 🟢 Normal | 0.000 |  |
| 2027-01-02 14:02:17 | Kalawellawa (Millakanda) (Kalu Ganga) | 2.15 | 🟢 Normal | -0.020 |  |
| 2027-01-02 14:02:17 | Ellagawa (Kalu Ganga) | 4.48 | 🟢 Normal | -0.011 |  |
| 2027-01-02 14:02:12 | Yaka Wewa (Ma Oya) | 0.57 | 🟢 Normal | 0.000 |  |
| 2027-01-02 14:02:08 | Nawalapitiya (Mahaweli Ganga) | 0.93 | 🟢 Normal | 0.000 |  |
| 2027-01-02 14:02:06 | Hanwella (Kelani Ganga) | 0.67 | 🟢 Normal | -0.010 |  |
| 2027-01-02 14:00:54 | Thanamalwila (Kirindi Oya) | 1.19 | 🟢 Normal | -0.020 |  |
| 2027-01-02 14:00:46 | Manampitiya (Mahaweli Ganga) | 2.22 | 🟢 Normal | -0.020 |  |
| 2027-01-02 14:00:15 | Nakkala (Kumbukkan Oya) | 1.46 | 🟢 Normal | 0.000 |  |
| 2027-01-02 14:00:09 | Weraganthota (Mahaweli Ganga) | -0.82 | 🟢 Normal | 0.193 | 🔺 Rising |

## Latest by Station

*⌛ = Latest measurement is older than **24 hours**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2027-01-02 14:00:09 | Weraganthota (Mahaweli Ganga) | -0.82 | 🟢 Normal | 0.193 | 🔺 Rising |
| 2027-01-02 14:04:17 | Nagalagam Street (Kelani Ganga) | 0.21 | 🟢 Normal | 0.032 | 🔺 Rising |
| 2027-01-02 14:04:55 | Rathnapura (Kalu Ganga) | 0.95 | 🟢 Normal | 0.011 | 🔺 Rising |
| 2027-01-02 13:03:44 | Thanthirimale (Malwathu Oya) | 1.08 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2027-01-02 14:02:18 | Kithulgala (Kelani Ganga) | 1.43 | 🟢 Normal | 0.000 |  |
| 2027-01-02 14:00:15 | Nakkala (Kumbukkan Oya) | 1.46 | 🟢 Normal | 0.000 |  |
| 2027-01-02 14:03:50 | Moragaswewa (Deduru Oya) | 0.35 | 🟢 Normal | 0.000 |  |
| 2027-01-02 14:02:08 | Nawalapitiya (Mahaweli Ganga) | 0.93 | 🟢 Normal | 0.000 |  |
| 2027-01-02 14:02:12 | Yaka Wewa (Ma Oya) | 0.57 | 🟢 Normal | 0.000 |  |
| 2027-01-02 14:05:38 | Galgamuwa (Mee Oya) | 0.29 | 🟢 Normal | 0.000 |  |
| 2027-01-02 14:04:05 | Pitabeddara (Nilwala Ganga) | 0.70 | 🟢 Normal | 0.000 |  |
| 2027-01-02 14:06:52 | Norwood (Kelani Ganga) | 0.67 | 🟢 Normal | 0.000 |  |
| 2027-01-02 14:03:44 | Panadugama (Nilwala Ganga) | 2.60 | 🟢 Normal | 0.000 |  |
| 2027-01-02 14:03:53 | Moraketiya (Walawe Ganga) | 1.01 | 🟢 Normal | 0.000 |  |
| 2027-01-02 14:21:42 | Dunamale (Aththanagalu Oya) | 1.28 | 🟢 Normal | 0.000 |  |
| 2027-01-02 14:04:40 | Katharagama (Menik Ganga) | 0.57 | 🟢 Normal | 0.000 |  |
| 2027-01-02 14:04:14 | Holombuwa (Kelani Ganga) | 0.43 | 🟢 Normal | 0.000 |  |
| 2027-01-02 14:14:15 | Urawa (Nilwala Ganga) | 0.55 | 🟢 Normal | 0.000 |  |
| 2027-01-02 14:03:41 | Thalgahagoda (Nilwala Ganga) | 0.28 | 🟢 Normal | 0.000 |  |
| 2027-01-02 14:02:18 | Kuda Oya (Kirindi Oya) | 1.41 | 🟢 Normal | 0.000 |  |
| 2027-01-02 14:22:02 | Siyambalanduwa (Heda Oya) | 1.12 | 🟢 Normal | -0.007 |  |
| 2027-01-02 14:12:49 | Padiyathalawa (Maduru Oya) | 1.14 | 🟢 Normal | -0.009 |  |
| 2027-01-02 14:04:04 | Wellawaya (Kirindi Oya) | 1.26 | 🟢 Normal | -0.010 |  |
| 2027-01-02 14:06:40 | Peradeniya (Mahaweli Ganga) | 1.58 | 🟢 Normal | -0.010 |  |
| 2027-01-02 14:03:39 | Horowpothana (Yan Oya) | 2.40 | 🟢 Normal | -0.010 |  |
| 2027-01-02 14:02:06 | Hanwella (Kelani Ganga) | 0.67 | 🟢 Normal | -0.010 |  |
| 2027-01-02 14:04:57 | Glencourse (Kelani Ganga) | 8.90 | 🟢 Normal | -0.010 |  |
| 2027-01-02 14:02:17 | Ellagawa (Kalu Ganga) | 4.48 | 🟢 Normal | -0.011 |  |
| 2027-01-02 14:02:42 | Deraniyagala (Kelani Ganga) | 0.38 | 🟢 Normal | -0.011 |  |
| 2027-01-02 14:02:46 | Giriulla (Maha Oya) | 1.05 | 🟢 Normal | -0.011 |  |
| 2027-01-02 14:02:21 | Badalgama (Maha Oya) | 2.15 | 🟢 Normal | -0.012 |  |
| 2027-01-02 14:09:45 | Thaldena (Mahaweli Ganga) | 0.96 | 🟢 Normal | -0.017 |  |
| 2027-01-02 14:02:46 | Baddegama (Gin Ganga) | 1.09 | 🟢 Normal | -0.019 |  |
| 2027-01-02 14:02:17 | Kalawellawa (Millakanda) (Kalu Ganga) | 2.15 | 🟢 Normal | -0.020 |  |
| 2027-01-02 14:00:54 | Thanamalwila (Kirindi Oya) | 1.19 | 🟢 Normal | -0.020 |  |
| 2027-01-02 14:00:46 | Manampitiya (Mahaweli Ganga) | 2.22 | 🟢 Normal | -0.020 |  |
| 2027-01-02 14:08:37 | Magura (Kalu Ganga) | 1.47 | 🟢 Normal | -0.021 |  |
| 2027-01-02 14:02:44 | Thawalama (Gin Ganga) | 1.42 | 🟢 Normal | -0.026 |  |
| 2027-01-02 14:03:41 | Putupaula (Kalu Ganga) | 0.35 | 🟢 Normal | -0.039 |  |

## River Water Level Charts by Station

### Weraganthota (Mahaweli Ganga)

![Weraganthota](images/stations/weraganthota.png)

### Nagalagam Street (Kelani Ganga)

![Nagalagam Street](images/stations/nagalagam-street.png)

### Rathnapura (Kalu Ganga)

![Rathnapura](images/stations/rathnapura.png)

### Thanthirimale (Malwathu Oya)

![Thanthirimale](images/stations/thanthirimale.png)

### Kithulgala (Kelani Ganga)

![Kithulgala](images/stations/kithulgala.png)

### Nakkala (Kumbukkan Oya)

![Nakkala](images/stations/nakkala.png)

### Moragaswewa (Deduru Oya)

![Moragaswewa](images/stations/moragaswewa.png)

### Nawalapitiya (Mahaweli Ganga)

![Nawalapitiya](images/stations/nawalapitiya.png)

### Yaka Wewa (Ma Oya)

![Yaka Wewa](images/stations/yaka-wewa.png)

### Galgamuwa (Mee Oya)

![Galgamuwa](images/stations/galgamuwa.png)

### Pitabeddara (Nilwala Ganga)

![Pitabeddara](images/stations/pitabeddara.png)

### Norwood (Kelani Ganga)

![Norwood](images/stations/norwood.png)

### Panadugama (Nilwala Ganga)

![Panadugama](images/stations/panadugama.png)

### Moraketiya (Walawe Ganga)

![Moraketiya](images/stations/moraketiya.png)

### Dunamale (Aththanagalu Oya)

![Dunamale](images/stations/dunamale.png)

### Katharagama (Menik Ganga)

![Katharagama](images/stations/katharagama.png)

### Holombuwa (Kelani Ganga)

![Holombuwa](images/stations/holombuwa.png)

### Urawa (Nilwala Ganga)

![Urawa](images/stations/urawa.png)

### Thalgahagoda (Nilwala Ganga)

![Thalgahagoda](images/stations/thalgahagoda.png)

### Kuda Oya (Kirindi Oya)

![Kuda Oya](images/stations/kuda-oya.png)

### Siyambalanduwa (Heda Oya)

![Siyambalanduwa](images/stations/siyambalanduwa.png)

### Padiyathalawa (Maduru Oya)

![Padiyathalawa](images/stations/padiyathalawa.png)

### Wellawaya (Kirindi Oya)

![Wellawaya](images/stations/wellawaya.png)

### Peradeniya (Mahaweli Ganga)

![Peradeniya](images/stations/peradeniya.png)

### Horowpothana (Yan Oya)

![Horowpothana](images/stations/horowpothana.png)

### Hanwella (Kelani Ganga)

![Hanwella](images/stations/hanwella.png)

### Glencourse (Kelani Ganga)

![Glencourse](images/stations/glencourse.png)

### Ellagawa (Kalu Ganga)

![Ellagawa](images/stations/ellagawa.png)

### Deraniyagala (Kelani Ganga)

![Deraniyagala](images/stations/deraniyagala.png)

### Giriulla (Maha Oya)

![Giriulla](images/stations/giriulla.png)

### Badalgama (Maha Oya)

![Badalgama](images/stations/badalgama.png)

### Thaldena (Mahaweli Ganga)

![Thaldena](images/stations/thaldena.png)

### Baddegama (Gin Ganga)

![Baddegama](images/stations/baddegama.png)

### Kalawellawa (Millakanda) (Kalu Ganga)

![Kalawellawa (Millakanda)](images/stations/kalawellawa-(millakanda).png)

### Thanamalwila (Kirindi Oya)

![Thanamalwila](images/stations/thanamalwila.png)

### Manampitiya (Mahaweli Ganga)

![Manampitiya](images/stations/manampitiya.png)

### Magura (Kalu Ganga)

![Magura](images/stations/magura.png)

### Thawalama (Gin Ganga)

![Thawalama](images/stations/thawalama.png)

### Putupaula (Kalu Ganga)

![Putupaula](images/stations/putupaula.png)

![Maintainer](https://img.shields.io/badge/maintainer-nuuuwan-red)
![MadeWith](https://img.shields.io/badge/made_with-python-blue)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)