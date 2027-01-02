# lk_irrigation 🇱🇰

![Status: Live](https://img.shields.io/badge/status-live-brightgreen)
![LastUpdated](https://img.shields.io/badge/last_updated-2027--01--02_07:27:35-green)

Realtime Data about *River Water Levels* in Sri Lanka, from the [Irrigation Deptartment](https://www.irrigation.gov.lk)'s [Hydrology and Disaster Management](https://www.irrigation.gov.lk/web/index.php?option=com_content&view=article&id=27&Itemid=128&lang=en) Division.

- [Complete Dataset](data/rwlds) with **359,113 measurements** from **39** stations.
- [Scrape and load logic](src/lk_irrigation/rwld/RiverWaterLevelDataLoadMixin.py)
- [Original Data source](https://www.arcgis.com/apps/dashboards/2cffe83c9ff5497d97375498bdf3ff38)

🇱🇰 River water alerts: No active alerts.
Source: Sri Lanka Irrigation Department https://www.irrigation.gov.lk
Repo: https://github.com/nuuuwan/lk_irrigation
## River Water Level Map

![River Water Level Map](images/map.png)

## Latest measurements

*There were **35** measurements in the last **1 hour**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2027-01-02 07:27:35 | Moraketiya (Walawe Ganga) | 1.02 | 🟢 Normal | 0.014 | 🔺 Rising |
| 2027-01-02 07:26:50 | Dunamale (Aththanagalu Oya) | 1.39 | 🟢 Normal | -0.021 |  |
| 2027-01-02 07:20:13 | Urawa (Nilwala Ganga) | 0.56 | 🟢 Normal | 0.000 |  |
| 2027-01-02 07:15:16 | Horowpothana (Yan Oya) | 2.47 | 🟢 Normal | -0.009 |  |
| 2027-01-02 07:14:30 | Siyambalanduwa (Heda Oya) | 1.17 | 🟢 Normal | 0.000 |  |
| 2027-01-02 07:09:20 | Baddegama (Gin Ganga) | 1.21 | 🟢 Normal | -0.010 |  |
| 2027-01-02 07:08:12 | Thanamalwila (Kirindi Oya) | 1.38 | 🟢 Normal | -0.019 |  |
| 2027-01-02 07:07:36 | Magura (Kalu Ganga) | 1.68 | 🟢 Normal | 0.009 | 🔺 Rising |
| 2027-01-02 07:07:24 | Norwood (Kelani Ganga) | 0.68 | 🟢 Normal | 0.039 | 🔺 Rising |
| 2027-01-02 07:07:04 | Putupaula (Kalu Ganga) | 0.47 | 🟢 Normal | -0.055 |  |
| 2027-01-02 07:06:51 | Katharagama (Menik Ganga) | 0.57 | 🟢 Normal | 0.069 | 🔺 Rising |
| 2027-01-02 07:06:26 | Holombuwa (Kelani Ganga) | 0.38 | 🟢 Normal | 0.000 |  |
| 2027-01-02 07:05:20 | Rathnapura (Kalu Ganga) | 1.10 | 🟢 Normal | 0.000 |  |
| 2027-01-02 07:05:14 | Peradeniya (Mahaweli Ganga) | 1.70 | 🟢 Normal | 0.000 |  |
| 2027-01-02 07:04:52 | Thaldena (Mahaweli Ganga) | 1.00 | 🟢 Normal | 0.000 |  |
| 2027-01-02 07:04:47 | Badalgama (Maha Oya) | 2.18 | 🟢 Normal | 0.000 |  |
| 2027-01-02 07:04:35 | Glencourse (Kelani Ganga) | 8.98 | 🟢 Normal | -0.122 |  |
| 2027-01-02 07:03:55 | Thalgahagoda (Nilwala Ganga) | 0.32 | 🟢 Normal | -0.099 |  |
| 2027-01-02 07:03:53 | Hanwella (Kelani Ganga) | 0.75 | 🟢 Normal | 0.054 | 🔺 Rising |
| 2027-01-02 07:03:51 | Thawalama (Gin Ganga) | 1.49 | 🟢 Normal | 0.000 |  |
| 2027-01-02 07:03:48 | Manampitiya (Mahaweli Ganga) | 2.33 | 🟢 Normal | -0.029 |  |
| 2027-01-02 07:03:45 | Kalawellawa (Millakanda) (Kalu Ganga) | 2.40 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2027-01-02 07:02:45 | Deraniyagala (Kelani Ganga) | 0.39 | 🟢 Normal | -0.011 |  |
| 2027-01-02 07:02:37 | Wellawaya (Kirindi Oya) | 1.28 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2027-01-02 07:02:35 | Ellagawa (Kalu Ganga) | 4.53 | 🟢 Normal | -0.020 |  |
| 2027-01-02 07:02:34 | Thawalama (Gin Ganga) | 1.49 | 🟢 Normal | 0.000 |  |
| 2027-01-02 07:02:21 | Nagalagam Street (Kelani Ganga) | 0.34 | 🟢 Normal | 0.000 |  |
| 2027-01-02 07:02:13 | Kithulgala (Kelani Ganga) | 1.55 | 🟢 Normal | -0.010 |  |
| 2027-01-02 07:01:56 | Weraganthota (Mahaweli Ganga) | -0.90 | 🟢 Normal | -0.215 |  |
| 2027-01-02 07:01:43 | Nawalapitiya (Mahaweli Ganga) | 0.92 | 🟢 Normal | 0.000 |  |
| 2027-01-02 07:01:25 | Padiyathalawa (Maduru Oya) | 1.21 | 🟢 Normal | 0.000 |  |
| 2027-01-02 07:01:19 | Kuda Oya (Kirindi Oya) | 1.43 | 🟢 Normal | 0.000 |  |
| 2027-01-02 07:00:51 | Moragaswewa (Deduru Oya) | 0.38 | 🟢 Normal | 0.000 |  |
| 2027-01-02 07:00:18 | Pitabeddara (Nilwala Ganga) | 0.74 | 🟢 Normal | 0.000 |  |
| 2027-01-02 07:00:17 | Nakkala (Kumbukkan Oya) | 1.51 | 🟢 Normal | -0.011 |  |

## Latest by Station

*⌛ = Latest measurement is older than **24 hours**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2027-01-02 07:06:51 | Katharagama (Menik Ganga) | 0.57 | 🟢 Normal | 0.069 | 🔺 Rising |
| 2027-01-02 07:03:53 | Hanwella (Kelani Ganga) | 0.75 | 🟢 Normal | 0.054 | 🔺 Rising |
| 2027-01-02 07:07:24 | Norwood (Kelani Ganga) | 0.68 | 🟢 Normal | 0.039 | 🔺 Rising |
| 2027-01-02 07:27:35 | Moraketiya (Walawe Ganga) | 1.02 | 🟢 Normal | 0.014 | 🔺 Rising |
| 2027-01-02 07:03:45 | Kalawellawa (Millakanda) (Kalu Ganga) | 2.40 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2027-01-02 07:02:37 | Wellawaya (Kirindi Oya) | 1.28 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2027-01-02 07:07:36 | Magura (Kalu Ganga) | 1.68 | 🟢 Normal | 0.009 | 🔺 Rising |
| 2027-01-02 07:00:51 | Moragaswewa (Deduru Oya) | 0.38 | 🟢 Normal | 0.000 |  |
| 2027-01-02 07:01:43 | Nawalapitiya (Mahaweli Ganga) | 0.92 | 🟢 Normal | 0.000 |  |
| 2027-01-02 06:07:16 | Yaka Wewa (Ma Oya) | 0.58 | 🟢 Normal | 0.000 |  |
| 2027-01-02 07:00:18 | Pitabeddara (Nilwala Ganga) | 0.74 | 🟢 Normal | 0.000 |  |
| 2027-01-02 07:01:25 | Padiyathalawa (Maduru Oya) | 1.21 | 🟢 Normal | 0.000 |  |
| 2027-01-02 07:02:21 | Nagalagam Street (Kelani Ganga) | 0.34 | 🟢 Normal | 0.000 |  |
| 2027-01-02 07:14:30 | Siyambalanduwa (Heda Oya) | 1.17 | 🟢 Normal | 0.000 |  |
| 2027-01-02 07:04:52 | Thaldena (Mahaweli Ganga) | 1.00 | 🟢 Normal | 0.000 |  |
| 2027-01-02 07:04:47 | Badalgama (Maha Oya) | 2.18 | 🟢 Normal | 0.000 |  |
| 2027-01-02 07:06:26 | Holombuwa (Kelani Ganga) | 0.38 | 🟢 Normal | 0.000 |  |
| 2027-01-02 07:05:20 | Rathnapura (Kalu Ganga) | 1.10 | 🟢 Normal | 0.000 |  |
| 2027-01-02 07:03:51 | Thawalama (Gin Ganga) | 1.49 | 🟢 Normal | 0.000 |  |
| 2027-01-02 07:05:14 | Peradeniya (Mahaweli Ganga) | 1.70 | 🟢 Normal | 0.000 |  |
| 2027-01-02 07:20:13 | Urawa (Nilwala Ganga) | 0.56 | 🟢 Normal | 0.000 |  |
| 2027-01-02 07:01:19 | Kuda Oya (Kirindi Oya) | 1.43 | 🟢 Normal | 0.000 |  |
| 2027-01-02 06:00:24 | Galgamuwa (Mee Oya) | 0.30 | 🟢 Normal | -0.002 |  |
| 2027-01-02 07:15:16 | Horowpothana (Yan Oya) | 2.47 | 🟢 Normal | -0.009 |  |
| 2027-01-02 07:09:20 | Baddegama (Gin Ganga) | 1.21 | 🟢 Normal | -0.010 |  |
| 2027-01-02 06:04:53 | Giriulla (Maha Oya) | 1.07 | 🟢 Normal | -0.010 |  |
| 2027-01-01 18:00:07 | Thanthirimale (Malwathu Oya) | 1.19 | 🟢 Normal | -0.010 |  |
| 2027-01-02 07:02:13 | Kithulgala (Kelani Ganga) | 1.55 | 🟢 Normal | -0.010 |  |
| 2027-01-02 07:00:17 | Nakkala (Kumbukkan Oya) | 1.51 | 🟢 Normal | -0.011 |  |
| 2027-01-02 07:02:45 | Deraniyagala (Kelani Ganga) | 0.39 | 🟢 Normal | -0.011 |  |
| 2027-01-02 07:08:12 | Thanamalwila (Kirindi Oya) | 1.38 | 🟢 Normal | -0.019 |  |
| 2027-01-02 07:02:35 | Ellagawa (Kalu Ganga) | 4.53 | 🟢 Normal | -0.020 |  |
| 2027-01-02 07:26:50 | Dunamale (Aththanagalu Oya) | 1.39 | 🟢 Normal | -0.021 |  |
| 2027-01-02 06:11:26 | Panadugama (Nilwala Ganga) | 2.67 | 🟢 Normal | -0.025 |  |
| 2027-01-02 07:03:48 | Manampitiya (Mahaweli Ganga) | 2.33 | 🟢 Normal | -0.029 |  |
| 2027-01-02 07:07:04 | Putupaula (Kalu Ganga) | 0.47 | 🟢 Normal | -0.055 |  |
| 2027-01-02 07:03:55 | Thalgahagoda (Nilwala Ganga) | 0.32 | 🟢 Normal | -0.099 |  |
| 2027-01-02 07:04:35 | Glencourse (Kelani Ganga) | 8.98 | 🟢 Normal | -0.122 |  |
| 2027-01-02 07:01:56 | Weraganthota (Mahaweli Ganga) | -0.90 | 🟢 Normal | -0.215 |  |

## River Water Level Charts by Station

### Katharagama (Menik Ganga)

![Katharagama](images/stations/katharagama.png)

### Hanwella (Kelani Ganga)

![Hanwella](images/stations/hanwella.png)

### Norwood (Kelani Ganga)

![Norwood](images/stations/norwood.png)

### Moraketiya (Walawe Ganga)

![Moraketiya](images/stations/moraketiya.png)

### Kalawellawa (Millakanda) (Kalu Ganga)

![Kalawellawa (Millakanda)](images/stations/kalawellawa-(millakanda).png)

### Wellawaya (Kirindi Oya)

![Wellawaya](images/stations/wellawaya.png)

### Magura (Kalu Ganga)

![Magura](images/stations/magura.png)

### Moragaswewa (Deduru Oya)

![Moragaswewa](images/stations/moragaswewa.png)

### Nawalapitiya (Mahaweli Ganga)

![Nawalapitiya](images/stations/nawalapitiya.png)

### Yaka Wewa (Ma Oya)

![Yaka Wewa](images/stations/yaka-wewa.png)

### Pitabeddara (Nilwala Ganga)

![Pitabeddara](images/stations/pitabeddara.png)

### Padiyathalawa (Maduru Oya)

![Padiyathalawa](images/stations/padiyathalawa.png)

### Nagalagam Street (Kelani Ganga)

![Nagalagam Street](images/stations/nagalagam-street.png)

### Siyambalanduwa (Heda Oya)

![Siyambalanduwa](images/stations/siyambalanduwa.png)

### Thaldena (Mahaweli Ganga)

![Thaldena](images/stations/thaldena.png)

### Badalgama (Maha Oya)

![Badalgama](images/stations/badalgama.png)

### Holombuwa (Kelani Ganga)

![Holombuwa](images/stations/holombuwa.png)

### Rathnapura (Kalu Ganga)

![Rathnapura](images/stations/rathnapura.png)

### Thawalama (Gin Ganga)

![Thawalama](images/stations/thawalama.png)

### Peradeniya (Mahaweli Ganga)

![Peradeniya](images/stations/peradeniya.png)

### Urawa (Nilwala Ganga)

![Urawa](images/stations/urawa.png)

### Kuda Oya (Kirindi Oya)

![Kuda Oya](images/stations/kuda-oya.png)

### Galgamuwa (Mee Oya)

![Galgamuwa](images/stations/galgamuwa.png)

### Horowpothana (Yan Oya)

![Horowpothana](images/stations/horowpothana.png)

### Baddegama (Gin Ganga)

![Baddegama](images/stations/baddegama.png)

### Giriulla (Maha Oya)

![Giriulla](images/stations/giriulla.png)

### Thanthirimale (Malwathu Oya)

![Thanthirimale](images/stations/thanthirimale.png)

### Kithulgala (Kelani Ganga)

![Kithulgala](images/stations/kithulgala.png)

### Nakkala (Kumbukkan Oya)

![Nakkala](images/stations/nakkala.png)

### Deraniyagala (Kelani Ganga)

![Deraniyagala](images/stations/deraniyagala.png)

### Thanamalwila (Kirindi Oya)

![Thanamalwila](images/stations/thanamalwila.png)

### Ellagawa (Kalu Ganga)

![Ellagawa](images/stations/ellagawa.png)

### Dunamale (Aththanagalu Oya)

![Dunamale](images/stations/dunamale.png)

### Panadugama (Nilwala Ganga)

![Panadugama](images/stations/panadugama.png)

### Manampitiya (Mahaweli Ganga)

![Manampitiya](images/stations/manampitiya.png)

### Putupaula (Kalu Ganga)

![Putupaula](images/stations/putupaula.png)

### Thalgahagoda (Nilwala Ganga)

![Thalgahagoda](images/stations/thalgahagoda.png)

### Glencourse (Kelani Ganga)

![Glencourse](images/stations/glencourse.png)

### Weraganthota (Mahaweli Ganga)

![Weraganthota](images/stations/weraganthota.png)

![Maintainer](https://img.shields.io/badge/maintainer-nuuuwan-red)
![MadeWith](https://img.shields.io/badge/made_with-python-blue)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)