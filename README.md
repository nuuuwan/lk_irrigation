# lk_irrigation 🇱🇰

![Status: Live](https://img.shields.io/badge/status-live-brightgreen)
![LastUpdated](https://img.shields.io/badge/last_updated-2027--01--01_21:12:58-green)

Realtime Data about *River Water Levels* in Sri Lanka, from the [Irrigation Deptartment](https://www.irrigation.gov.lk)'s [Hydrology and Disaster Management](https://www.irrigation.gov.lk/web/index.php?option=com_content&view=article&id=27&Itemid=128&lang=en) Division.

- [Complete Dataset](data/rwlds) with **358,766 measurements** from **39** stations.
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
| 2027-01-01 21:12:58 | Pitabeddara (Nilwala Ganga) | 0.75 | 🟢 Normal | 0.000 |  |
| 2027-01-01 21:10:21 | Panadugama (Nilwala Ganga) | 2.83 | 🟢 Normal | -0.025 |  |
| 2027-01-01 21:09:52 | Thawalama (Gin Ganga) | 1.54 | 🟢 Normal | 0.019 | 🔺 Rising |
| 2027-01-01 21:09:26 | Horowpothana (Yan Oya) | 2.49 | 🟢 Normal | 0.000 |  |
| 2027-01-01 21:07:46 | Holombuwa (Kelani Ganga) | 0.41 | 🟢 Normal | 0.000 |  |
| 2027-01-01 21:07:26 | Thalgahagoda (Nilwala Ganga) | 0.29 | 🟢 Normal | 0.054 | 🔺 Rising |
| 2027-01-01 21:06:40 | Norwood (Kelani Ganga) | 0.67 | 🟢 Normal | 0.000 |  |
| 2027-01-01 21:06:12 | Urawa (Nilwala Ganga) | 0.57 | 🟢 Normal | 0.000 |  |
| 2027-01-01 21:06:07 | Peradeniya (Mahaweli Ganga) | 1.51 | 🟢 Normal | -0.010 |  |
| 2027-01-01 21:05:33 | Nawalapitiya (Mahaweli Ganga) | 0.94 | 🟢 Normal | 0.000 |  |
| 2027-01-01 21:05:33 | Kithulgala (Kelani Ganga) | 1.58 | 🟢 Normal | -0.142 |  |
| 2027-01-01 21:05:20 | Katharagama (Menik Ganga) | 0.33 | 🟢 Normal | 0.000 |  |
| 2027-01-01 21:05:18 | Padiyathalawa (Maduru Oya) | 1.35 | 🟢 Normal | -0.057 |  |
| 2027-01-01 21:04:27 | Baddegama (Gin Ganga) | 1.42 | 🟢 Normal | -0.029 |  |
| 2027-01-01 21:04:07 | Moraketiya (Walawe Ganga) | 0.99 | 🟢 Normal | 0.000 |  |
| 2027-01-01 21:03:48 | Thanamalwila (Kirindi Oya) | 1.41 | 🟢 Normal | 0.000 |  |
| 2027-01-01 21:03:11 | Dunamale (Aththanagalu Oya) | 1.68 | 🟢 Normal | -0.040 |  |
| 2027-01-01 21:03:08 | Kalawellawa (Millakanda) (Kalu Ganga) | 1.91 | 🟢 Normal | -0.030 |  |
| 2027-01-01 21:03:00 | Manampitiya (Mahaweli Ganga) | 2.65 | 🟢 Normal | 0.000 |  |
| 2027-01-01 21:02:49 | Glencourse (Kelani Ganga) | 9.05 | 🟢 Normal | 0.058 | 🔺 Rising |
| 2027-01-01 21:02:39 | Badalgama (Maha Oya) | 2.18 | 🟢 Normal | 0.000 |  |
| 2027-01-01 21:02:35 | Nakkala (Kumbukkan Oya) | 1.58 | 🟢 Normal | -0.020 |  |
| 2027-01-01 21:02:18 | Siyambalanduwa (Heda Oya) | 1.21 | 🟢 Normal | -0.010 |  |
| 2027-01-01 21:02:16 | Thaldena (Mahaweli Ganga) | 1.06 | 🟢 Normal | -0.011 |  |
| 2027-01-01 21:02:08 | Deraniyagala (Kelani Ganga) | 0.40 | 🟢 Normal | -0.012 |  |
| 2027-01-01 21:02:08 | Hanwella (Kelani Ganga) | 0.74 | 🟢 Normal | -0.020 |  |
| 2027-01-01 21:01:58 | Moragaswewa (Deduru Oya) | 0.41 | 🟢 Normal | 0.000 |  |
| 2027-01-01 21:01:50 | Nagalagam Street (Kelani Ganga) | 0.52 | 🟢 Normal | 0.000 |  |
| 2027-01-01 21:01:29 | Giriulla (Maha Oya) | 1.09 | 🟢 Normal | 0.000 |  |
| 2027-01-01 21:01:29 | Rathnapura (Kalu Ganga) | 1.22 | 🟢 Normal | -0.020 |  |
| 2027-01-01 21:01:21 | Putupaula (Kalu Ganga) | 0.38 | 🟢 Normal | -0.023 |  |
| 2027-01-01 21:01:16 | Nagalagam Street (Kelani Ganga) | 0.52 | 🟢 Normal | 0.000 |  |
| 2027-01-01 21:01:14 | Kuda Oya (Kirindi Oya) | 1.46 | 🟢 Normal | -0.010 |  |
| 2027-01-01 21:00:42 | Yaka Wewa (Ma Oya) | 0.58 | 🟢 Normal | 0.000 |  |
| 2027-01-01 21:00:37 | Magura (Kalu Ganga) | 1.47 | 🟢 Normal | 0.020 | 🔺 Rising |
| 2027-01-01 21:00:22 | Wellawaya (Kirindi Oya) | 1.25 | 🟢 Normal | 0.000 |  |
| 2027-01-01 20:46:37 | Panadugama (Nilwala Ganga) | 2.84 | 🟢 Normal | -0.025 |  |
| 2027-01-01 20:46:23 | Panadugama (Nilwala Ganga) | 2.85 | 🟢 Normal | -0.025 |  |

## Latest by Station

*⌛ = Latest measurement is older than **24 hours**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2027-01-01 18:02:45 | Weraganthota (Mahaweli Ganga) | -0.48 | 🟢 Normal | 0.198 | 🔺 Rising |
| 2027-01-01 21:02:49 | Glencourse (Kelani Ganga) | 9.05 | 🟢 Normal | 0.058 | 🔺 Rising |
| 2027-01-01 21:07:26 | Thalgahagoda (Nilwala Ganga) | 0.29 | 🟢 Normal | 0.054 | 🔺 Rising |
| 2027-01-01 21:00:37 | Magura (Kalu Ganga) | 1.47 | 🟢 Normal | 0.020 | 🔺 Rising |
| 2027-01-01 21:09:52 | Thawalama (Gin Ganga) | 1.54 | 🟢 Normal | 0.019 | 🔺 Rising |
| 2027-01-01 21:00:22 | Wellawaya (Kirindi Oya) | 1.25 | 🟢 Normal | 0.000 |  |
| 2027-01-01 21:01:58 | Moragaswewa (Deduru Oya) | 0.41 | 🟢 Normal | 0.000 |  |
| 2027-01-01 21:05:33 | Nawalapitiya (Mahaweli Ganga) | 0.94 | 🟢 Normal | 0.000 |  |
| 2027-01-01 21:00:42 | Yaka Wewa (Ma Oya) | 0.58 | 🟢 Normal | 0.000 |  |
| 2027-01-01 21:01:29 | Giriulla (Maha Oya) | 1.09 | 🟢 Normal | 0.000 |  |
| 2027-01-01 21:09:26 | Horowpothana (Yan Oya) | 2.49 | 🟢 Normal | 0.000 |  |
| 2027-01-01 18:00:10 | Galgamuwa (Mee Oya) | 0.32 | 🟢 Normal | 0.000 |  |
| 2027-01-01 21:12:58 | Pitabeddara (Nilwala Ganga) | 0.75 | 🟢 Normal | 0.000 |  |
| 2027-01-01 21:06:40 | Norwood (Kelani Ganga) | 0.67 | 🟢 Normal | 0.000 |  |
| 2027-01-01 21:01:50 | Nagalagam Street (Kelani Ganga) | 0.52 | 🟢 Normal | 0.000 |  |
| 2027-01-01 21:04:07 | Moraketiya (Walawe Ganga) | 0.99 | 🟢 Normal | 0.000 |  |
| 2027-01-01 21:05:20 | Katharagama (Menik Ganga) | 0.33 | 🟢 Normal | 0.000 |  |
| 2027-01-01 21:02:39 | Badalgama (Maha Oya) | 2.18 | 🟢 Normal | 0.000 |  |
| 2027-01-01 21:07:46 | Holombuwa (Kelani Ganga) | 0.41 | 🟢 Normal | 0.000 |  |
| 2027-01-01 21:03:00 | Manampitiya (Mahaweli Ganga) | 2.65 | 🟢 Normal | 0.000 |  |
| 2027-01-01 21:06:12 | Urawa (Nilwala Ganga) | 0.57 | 🟢 Normal | 0.000 |  |
| 2027-01-01 21:03:48 | Thanamalwila (Kirindi Oya) | 1.41 | 🟢 Normal | 0.000 |  |
| 2027-01-01 21:06:07 | Peradeniya (Mahaweli Ganga) | 1.51 | 🟢 Normal | -0.010 |  |
| 2027-01-01 21:02:18 | Siyambalanduwa (Heda Oya) | 1.21 | 🟢 Normal | -0.010 |  |
| 2027-01-01 21:01:14 | Kuda Oya (Kirindi Oya) | 1.46 | 🟢 Normal | -0.010 |  |
| 2027-01-01 18:00:07 | Thanthirimale (Malwathu Oya) | 1.19 | 🟢 Normal | -0.010 |  |
| 2027-01-01 20:01:08 | Ellagawa (Kalu Ganga) | 4.60 | 🟢 Normal | -0.010 |  |
| 2027-01-01 21:02:16 | Thaldena (Mahaweli Ganga) | 1.06 | 🟢 Normal | -0.011 |  |
| 2027-01-01 21:02:08 | Deraniyagala (Kelani Ganga) | 0.40 | 🟢 Normal | -0.012 |  |
| 2027-01-01 21:02:35 | Nakkala (Kumbukkan Oya) | 1.58 | 🟢 Normal | -0.020 |  |
| 2027-01-01 21:02:08 | Hanwella (Kelani Ganga) | 0.74 | 🟢 Normal | -0.020 |  |
| 2027-01-01 21:01:29 | Rathnapura (Kalu Ganga) | 1.22 | 🟢 Normal | -0.020 |  |
| 2027-01-01 21:01:21 | Putupaula (Kalu Ganga) | 0.38 | 🟢 Normal | -0.023 |  |
| 2027-01-01 21:10:21 | Panadugama (Nilwala Ganga) | 2.83 | 🟢 Normal | -0.025 |  |
| 2027-01-01 21:04:27 | Baddegama (Gin Ganga) | 1.42 | 🟢 Normal | -0.029 |  |
| 2027-01-01 21:03:08 | Kalawellawa (Millakanda) (Kalu Ganga) | 1.91 | 🟢 Normal | -0.030 |  |
| 2027-01-01 21:03:11 | Dunamale (Aththanagalu Oya) | 1.68 | 🟢 Normal | -0.040 |  |
| 2027-01-01 21:05:18 | Padiyathalawa (Maduru Oya) | 1.35 | 🟢 Normal | -0.057 |  |
| 2027-01-01 21:05:33 | Kithulgala (Kelani Ganga) | 1.58 | 🟢 Normal | -0.142 |  |

## River Water Level Charts by Station

### Weraganthota (Mahaweli Ganga)

![Weraganthota](images/stations/weraganthota.png)

### Glencourse (Kelani Ganga)

![Glencourse](images/stations/glencourse.png)

### Thalgahagoda (Nilwala Ganga)

![Thalgahagoda](images/stations/thalgahagoda.png)

### Magura (Kalu Ganga)

![Magura](images/stations/magura.png)

### Thawalama (Gin Ganga)

![Thawalama](images/stations/thawalama.png)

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

### Horowpothana (Yan Oya)

![Horowpothana](images/stations/horowpothana.png)

### Galgamuwa (Mee Oya)

![Galgamuwa](images/stations/galgamuwa.png)

### Pitabeddara (Nilwala Ganga)

![Pitabeddara](images/stations/pitabeddara.png)

### Norwood (Kelani Ganga)

![Norwood](images/stations/norwood.png)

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

### Manampitiya (Mahaweli Ganga)

![Manampitiya](images/stations/manampitiya.png)

### Urawa (Nilwala Ganga)

![Urawa](images/stations/urawa.png)

### Thanamalwila (Kirindi Oya)

![Thanamalwila](images/stations/thanamalwila.png)

### Peradeniya (Mahaweli Ganga)

![Peradeniya](images/stations/peradeniya.png)

### Siyambalanduwa (Heda Oya)

![Siyambalanduwa](images/stations/siyambalanduwa.png)

### Kuda Oya (Kirindi Oya)

![Kuda Oya](images/stations/kuda-oya.png)

### Thanthirimale (Malwathu Oya)

![Thanthirimale](images/stations/thanthirimale.png)

### Ellagawa (Kalu Ganga)

![Ellagawa](images/stations/ellagawa.png)

### Thaldena (Mahaweli Ganga)

![Thaldena](images/stations/thaldena.png)

### Deraniyagala (Kelani Ganga)

![Deraniyagala](images/stations/deraniyagala.png)

### Nakkala (Kumbukkan Oya)

![Nakkala](images/stations/nakkala.png)

### Hanwella (Kelani Ganga)

![Hanwella](images/stations/hanwella.png)

### Rathnapura (Kalu Ganga)

![Rathnapura](images/stations/rathnapura.png)

### Putupaula (Kalu Ganga)

![Putupaula](images/stations/putupaula.png)

### Panadugama (Nilwala Ganga)

![Panadugama](images/stations/panadugama.png)

### Baddegama (Gin Ganga)

![Baddegama](images/stations/baddegama.png)

### Kalawellawa (Millakanda) (Kalu Ganga)

![Kalawellawa (Millakanda)](images/stations/kalawellawa-(millakanda).png)

### Dunamale (Aththanagalu Oya)

![Dunamale](images/stations/dunamale.png)

### Padiyathalawa (Maduru Oya)

![Padiyathalawa](images/stations/padiyathalawa.png)

### Kithulgala (Kelani Ganga)

![Kithulgala](images/stations/kithulgala.png)

![Maintainer](https://img.shields.io/badge/maintainer-nuuuwan-red)
![MadeWith](https://img.shields.io/badge/made_with-python-blue)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)