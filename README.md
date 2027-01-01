# lk_irrigation 🇱🇰

![Status: Live](https://img.shields.io/badge/status-live-brightgreen)
![LastUpdated](https://img.shields.io/badge/last_updated-2027--01--01_23:02:35-green)

Realtime Data about *River Water Levels* in Sri Lanka, from the [Irrigation Deptartment](https://www.irrigation.gov.lk)'s [Hydrology and Disaster Management](https://www.irrigation.gov.lk/web/index.php?option=com_content&view=article&id=27&Itemid=128&lang=en) Division.

- [Complete Dataset](data/rwlds) with **358,817 measurements** from **39** stations.
- [Scrape and load logic](src/lk_irrigation/rwld/RiverWaterLevelDataLoadMixin.py)
- [Original Data source](https://www.arcgis.com/apps/dashboards/2cffe83c9ff5497d97375498bdf3ff38)

🇱🇰 River water alerts: No active alerts.
Source: Sri Lanka Irrigation Department https://www.irrigation.gov.lk
Repo: https://github.com/nuuuwan/lk_irrigation
## River Water Level Map

![River Water Level Map](images/map.png)

## Latest measurements

*There were **19** measurements in the last **1 hour**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2027-01-01 23:02:35 | Badalgama (Maha Oya) | 2.18 | 🟢 Normal | 0.000 |  |
| 2027-01-01 23:02:29 | Siyambalanduwa (Heda Oya) | 1.18 | 🟢 Normal | -0.010 |  |
| 2027-01-01 23:02:27 | Peradeniya (Mahaweli Ganga) | 2.00 | 🟢 Normal | 0.275 | 🔺 Rising |
| 2027-01-01 23:02:19 | Rathnapura (Kalu Ganga) | 1.18 | 🟢 Normal | -0.021 |  |
| 2027-01-01 23:02:13 | Giriulla (Maha Oya) | 1.09 | 🟢 Normal | 0.000 |  |
| 2027-01-01 23:02:07 | Nakkala (Kumbukkan Oya) | 1.56 | 🟢 Normal | -0.020 |  |
| 2027-01-01 23:01:49 | Kuda Oya (Kirindi Oya) | 1.46 | 🟢 Normal | 0.000 |  |
| 2027-01-01 23:01:43 | Thanamalwila (Kirindi Oya) | 1.41 | 🟢 Normal | 0.000 |  |
| 2027-01-01 23:01:35 | Yaka Wewa (Ma Oya) | 0.58 | 🟢 Normal | 0.000 |  |
| 2027-01-01 23:01:35 | Ellagawa (Kalu Ganga) | 4.58 | 🟢 Normal | -0.010 |  |
| 2027-01-01 23:01:33 | Horowpothana (Yan Oya) | 2.48 | 🟢 Normal | -0.010 |  |
| 2027-01-01 23:01:26 | Manampitiya (Mahaweli Ganga) | 2.64 | 🟢 Normal | -0.011 |  |
| 2027-01-01 23:01:23 | Padiyathalawa (Maduru Oya) | 1.28 | 🟢 Normal | -0.021 |  |
| 2027-01-01 23:01:05 | Nawalapitiya (Mahaweli Ganga) | 0.93 | 🟢 Normal | -0.011 |  |
| 2027-01-01 23:01:01 | Pitabeddara (Nilwala Ganga) | 0.74 | 🟢 Normal | -0.011 |  |
| 2027-01-01 23:00:51 | Glencourse (Kelani Ganga) | 9.15 | 🟢 Normal | 0.050 | 🔺 Rising |
| 2027-01-01 22:41:30 | Magura (Kalu Ganga) | 1.49 | 🟢 Normal | 0.012 | 🔺 Rising |
| 2027-01-01 22:19:04 | Putupaula (Kalu Ganga) | 0.45 | 🟢 Normal | 0.054 | 🔺 Rising |
| 2027-01-01 22:16:46 | Thawalama (Gin Ganga) | 1.55 | 🟢 Normal | 0.009 | 🔺 Rising |

## Latest by Station

*⌛ = Latest measurement is older than **24 hours**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2027-01-01 23:02:27 | Peradeniya (Mahaweli Ganga) | 2.00 | 🟢 Normal | 0.275 | 🔺 Rising |
| 2027-01-01 18:02:45 | Weraganthota (Mahaweli Ganga) | -0.48 | 🟢 Normal | 0.198 | 🔺 Rising |
| 2027-01-01 22:11:52 | Thalgahagoda (Nilwala Ganga) | 0.35 | 🟢 Normal | 0.056 | 🔺 Rising |
| 2027-01-01 22:19:04 | Putupaula (Kalu Ganga) | 0.45 | 🟢 Normal | 0.054 | 🔺 Rising |
| 2027-01-01 23:00:51 | Glencourse (Kelani Ganga) | 9.15 | 🟢 Normal | 0.050 | 🔺 Rising |
| 2027-01-01 22:02:20 | Norwood (Kelani Ganga) | 0.69 | 🟢 Normal | 0.022 | 🔺 Rising |
| 2027-01-01 22:41:30 | Magura (Kalu Ganga) | 1.49 | 🟢 Normal | 0.012 | 🔺 Rising |
| 2027-01-01 22:16:46 | Thawalama (Gin Ganga) | 1.55 | 🟢 Normal | 0.009 | 🔺 Rising |
| 2027-01-01 22:00:14 | Wellawaya (Kirindi Oya) | 1.25 | 🟢 Normal | 0.000 |  |
| 2027-01-01 23:01:35 | Yaka Wewa (Ma Oya) | 0.58 | 🟢 Normal | 0.000 |  |
| 2027-01-01 23:02:13 | Giriulla (Maha Oya) | 1.09 | 🟢 Normal | 0.000 |  |
| 2027-01-01 18:00:10 | Galgamuwa (Mee Oya) | 0.32 | 🟢 Normal | 0.000 |  |
| 2027-01-01 22:03:14 | Deraniyagala (Kelani Ganga) | 0.40 | 🟢 Normal | 0.000 |  |
| 2027-01-01 22:02:29 | Nagalagam Street (Kelani Ganga) | 0.52 | 🟢 Normal | 0.000 |  |
| 2027-01-01 22:00:38 | Moraketiya (Walawe Ganga) | 0.99 | 🟢 Normal | 0.000 |  |
| 2027-01-01 22:04:46 | Katharagama (Menik Ganga) | 0.33 | 🟢 Normal | 0.000 |  |
| 2027-01-01 23:02:35 | Badalgama (Maha Oya) | 2.18 | 🟢 Normal | 0.000 |  |
| 2027-01-01 22:10:57 | Holombuwa (Kelani Ganga) | 0.41 | 🟢 Normal | 0.000 |  |
| 2027-01-01 22:04:36 | Urawa (Nilwala Ganga) | 0.57 | 🟢 Normal | 0.000 |  |
| 2027-01-01 23:01:49 | Kuda Oya (Kirindi Oya) | 1.46 | 🟢 Normal | 0.000 |  |
| 2027-01-01 23:01:43 | Thanamalwila (Kirindi Oya) | 1.41 | 🟢 Normal | 0.000 |  |
| 2027-01-01 23:02:29 | Siyambalanduwa (Heda Oya) | 1.18 | 🟢 Normal | -0.010 |  |
| 2027-01-01 22:10:54 | Panadugama (Nilwala Ganga) | 2.82 | 🟢 Normal | -0.010 |  |
| 2027-01-01 23:01:33 | Horowpothana (Yan Oya) | 2.48 | 🟢 Normal | -0.010 |  |
| 2027-01-01 23:01:35 | Ellagawa (Kalu Ganga) | 4.58 | 🟢 Normal | -0.010 |  |
| 2027-01-01 22:01:38 | Moragaswewa (Deduru Oya) | 0.40 | 🟢 Normal | -0.010 |  |
| 2027-01-01 22:01:55 | Thaldena (Mahaweli Ganga) | 1.05 | 🟢 Normal | -0.010 |  |
| 2027-01-01 18:00:07 | Thanthirimale (Malwathu Oya) | 1.19 | 🟢 Normal | -0.010 |  |
| 2027-01-01 23:01:26 | Manampitiya (Mahaweli Ganga) | 2.64 | 🟢 Normal | -0.011 |  |
| 2027-01-01 23:01:01 | Pitabeddara (Nilwala Ganga) | 0.74 | 🟢 Normal | -0.011 |  |
| 2027-01-01 23:01:05 | Nawalapitiya (Mahaweli Ganga) | 0.93 | 🟢 Normal | -0.011 |  |
| 2027-01-01 22:09:25 | Kithulgala (Kelani Ganga) | 1.56 | 🟢 Normal | -0.019 |  |
| 2027-01-01 22:04:05 | Baddegama (Gin Ganga) | 1.40 | 🟢 Normal | -0.020 |  |
| 2027-01-01 23:02:07 | Nakkala (Kumbukkan Oya) | 1.56 | 🟢 Normal | -0.020 |  |
| 2027-01-01 23:02:19 | Rathnapura (Kalu Ganga) | 1.18 | 🟢 Normal | -0.021 |  |
| 2027-01-01 23:01:23 | Padiyathalawa (Maduru Oya) | 1.28 | 🟢 Normal | -0.021 |  |
| 2027-01-01 22:07:41 | Kalawellawa (Millakanda) (Kalu Ganga) | 1.88 | 🟢 Normal | -0.028 |  |
| 2027-01-01 22:05:09 | Hanwella (Kelani Ganga) | 0.70 | 🟢 Normal | -0.038 |  |
| 2027-01-01 21:03:11 | Dunamale (Aththanagalu Oya) | 1.68 | 🟢 Normal | -0.040 |  |

## River Water Level Charts by Station

### Peradeniya (Mahaweli Ganga)

![Peradeniya](images/stations/peradeniya.png)

### Weraganthota (Mahaweli Ganga)

![Weraganthota](images/stations/weraganthota.png)

### Thalgahagoda (Nilwala Ganga)

![Thalgahagoda](images/stations/thalgahagoda.png)

### Putupaula (Kalu Ganga)

![Putupaula](images/stations/putupaula.png)

### Glencourse (Kelani Ganga)

![Glencourse](images/stations/glencourse.png)

### Norwood (Kelani Ganga)

![Norwood](images/stations/norwood.png)

### Magura (Kalu Ganga)

![Magura](images/stations/magura.png)

### Thawalama (Gin Ganga)

![Thawalama](images/stations/thawalama.png)

### Wellawaya (Kirindi Oya)

![Wellawaya](images/stations/wellawaya.png)

### Yaka Wewa (Ma Oya)

![Yaka Wewa](images/stations/yaka-wewa.png)

### Giriulla (Maha Oya)

![Giriulla](images/stations/giriulla.png)

### Galgamuwa (Mee Oya)

![Galgamuwa](images/stations/galgamuwa.png)

### Deraniyagala (Kelani Ganga)

![Deraniyagala](images/stations/deraniyagala.png)

### Nagalagam Street (Kelani Ganga)

![Nagalagam Street](images/stations/nagalagam-street.png)

### Moraketiya (Walawe Ganga)

![Moraketiya](images/stations/moraketiya.png)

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

### Thanamalwila (Kirindi Oya)

![Thanamalwila](images/stations/thanamalwila.png)

### Siyambalanduwa (Heda Oya)

![Siyambalanduwa](images/stations/siyambalanduwa.png)

### Panadugama (Nilwala Ganga)

![Panadugama](images/stations/panadugama.png)

### Horowpothana (Yan Oya)

![Horowpothana](images/stations/horowpothana.png)

### Ellagawa (Kalu Ganga)

![Ellagawa](images/stations/ellagawa.png)

### Moragaswewa (Deduru Oya)

![Moragaswewa](images/stations/moragaswewa.png)

### Thaldena (Mahaweli Ganga)

![Thaldena](images/stations/thaldena.png)

### Thanthirimale (Malwathu Oya)

![Thanthirimale](images/stations/thanthirimale.png)

### Manampitiya (Mahaweli Ganga)

![Manampitiya](images/stations/manampitiya.png)

### Pitabeddara (Nilwala Ganga)

![Pitabeddara](images/stations/pitabeddara.png)

### Nawalapitiya (Mahaweli Ganga)

![Nawalapitiya](images/stations/nawalapitiya.png)

### Kithulgala (Kelani Ganga)

![Kithulgala](images/stations/kithulgala.png)

### Baddegama (Gin Ganga)

![Baddegama](images/stations/baddegama.png)

### Nakkala (Kumbukkan Oya)

![Nakkala](images/stations/nakkala.png)

### Rathnapura (Kalu Ganga)

![Rathnapura](images/stations/rathnapura.png)

### Padiyathalawa (Maduru Oya)

![Padiyathalawa](images/stations/padiyathalawa.png)

### Kalawellawa (Millakanda) (Kalu Ganga)

![Kalawellawa (Millakanda)](images/stations/kalawellawa-(millakanda).png)

### Hanwella (Kelani Ganga)

![Hanwella](images/stations/hanwella.png)

### Dunamale (Aththanagalu Oya)

![Dunamale](images/stations/dunamale.png)

![Maintainer](https://img.shields.io/badge/maintainer-nuuuwan-red)
![MadeWith](https://img.shields.io/badge/made_with-python-blue)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)