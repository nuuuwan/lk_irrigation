# lk_irrigation 🇱🇰

![Status: Live](https://img.shields.io/badge/status-live-brightgreen)
![LastUpdated](https://img.shields.io/badge/last_updated-2026--12--05_12:08:07-green)

Realtime Data about *River Water Levels* in Sri Lanka, from the [Irrigation Deptartment](https://www.irrigation.gov.lk)'s [Hydrology and Disaster Management](https://www.irrigation.gov.lk/web/index.php?option=com_content&view=article&id=27&Itemid=128&lang=en) Division.

- [Complete Dataset](data/rwlds) with **334,211 measurements** from **39** stations.
- [Scrape and load logic](src/lk_irrigation/rwld/RiverWaterLevelDataLoadMixin.py)
- [Original Data source](https://www.arcgis.com/apps/dashboards/2cffe83c9ff5497d97375498bdf3ff38)

🇱🇰 River water alerts: 🟡 Thalgahagoda — Alert; 🟡 Kalawellawa (Millakanda) — Alert
Source: Sri Lanka Irrigation Department https://www.irrigation.gov.lk
Repo: https://github.com/nuuuwan/lk_irrigation
## River Water Level Map

![River Water Level Map](images/map.png)

## Latest measurements

*There were **40** measurements in the last **1 hour**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-05 12:08:07 | Peradeniya (Mahaweli Ganga) | 2.65 | 🟢 Normal | -0.019 |  |
| 2026-12-05 12:07:43 | Magura (Kalu Ganga) | 3.28 | 🟢 Normal | -0.142 |  |
| 2026-12-05 12:07:42 | Rathnapura (Kalu Ganga) | 1.57 | 🟢 Normal | -0.046 |  |
| 2026-12-05 12:06:41 | Katharagama (Menik Ganga) | -0.04 | 🟢 Normal | 0.000 |  |
| 2026-12-05 12:06:28 | Padiyathalawa (Maduru Oya) | 1.70 | 🟢 Normal | -0.092 |  |
| 2026-12-05 12:06:14 | Panadugama (Nilwala Ganga) | 4.69 | 🟢 Normal | -0.029 |  |
| 2026-12-05 12:06:14 | Baddegama (Gin Ganga) | 2.74 | 🟢 Normal | -0.021 |  |
| 2026-12-05 12:05:22 | Galgamuwa (Mee Oya) | 0.49 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-05 12:05:14 | Deraniyagala (Kelani Ganga) | 0.48 | 🟢 Normal | 0.000 |  |
| 2026-12-05 12:05:05 | Manampitiya (Mahaweli Ganga) | 2.48 | 🟢 Normal | 0.101 | 🔺 Rising |
| 2026-12-05 12:04:42 | Putupaula (Kalu Ganga) | 1.21 | 🟢 Normal | 0.009 | 🔺 Rising |
| 2026-12-05 12:04:39 | Badalgama (Maha Oya) | 2.77 | 🟢 Normal | -0.010 |  |
| 2026-12-05 12:04:30 | Nagalagam Street (Kelani Ganga) | 0.61 | 🟢 Normal | 0.032 | 🔺 Rising |
| 2026-12-05 12:04:09 | Norwood (Kelani Ganga) | 0.79 | 🟢 Normal | 0.000 |  |
| 2026-12-05 12:03:57 | Weraganthota (Mahaweli Ganga) | -0.93 | 🟢 Normal | -0.061 |  |
| 2026-12-05 12:03:57 | Nakkala (Kumbukkan Oya) | 1.41 | 🟢 Normal | -0.010 |  |
| 2026-12-05 12:03:24 | Thanthirimale (Malwathu Oya) | 1.77 | 🟢 Normal | -0.029 |  |
| 2026-12-05 12:03:19 | Wellawaya (Kirindi Oya) | 1.13 | 🟢 Normal | 0.000 |  |
| 2026-12-05 12:03:13 | Nawalapitiya (Mahaweli Ganga) | 1.16 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-05 12:03:13 | Glencourse (Kelani Ganga) | 9.97 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-05 12:03:11 | Thaldena (Mahaweli Ganga) | 1.16 | 🟢 Normal | 0.041 | 🔺 Rising |
| 2026-12-05 12:02:58 | Thanamalwila (Kirindi Oya) | 1.11 | 🟢 Normal | -0.020 |  |
| 2026-12-05 12:02:52 | Thawalama (Gin Ganga) | 2.25 | 🟢 Normal | 0.072 | 🔺 Rising |
| 2026-12-05 12:02:48 | Urawa (Nilwala Ganga) | 0.88 | 🟢 Normal | 0.000 |  |
| 2026-12-05 12:02:40 | Holombuwa (Kelani Ganga) | 0.76 | 🟢 Normal | 0.042 | 🔺 Rising |
| 2026-12-05 12:02:39 | Hanwella (Kelani Ganga) | 1.80 | 🟢 Normal | -0.010 |  |
| 2026-12-05 12:02:35 | Giriulla (Maha Oya) | 1.51 | 🟢 Normal | 0.000 |  |
| 2026-12-05 12:02:24 | Kalawellawa (Millakanda) (Kalu Ganga) | 5.06 | 🟡 Alert | -0.033 |  |
| 2026-12-05 12:02:17 | Ellagawa (Kalu Ganga) | 5.44 | 🟢 Normal | -0.040 |  |
| 2026-12-05 12:02:10 | Pitabeddara (Nilwala Ganga) | 1.46 | 🟢 Normal | -0.020 |  |
| 2026-12-05 12:01:52 | Kithulgala (Kelani Ganga) | 1.73 | 🟢 Normal | -0.023 |  |
| 2026-12-05 12:01:47 | Yaka Wewa (Ma Oya) | 0.78 | 🟢 Normal | 0.000 |  |
| 2026-12-05 12:01:36 | Dunamale (Aththanagalu Oya) | 2.08 | 🟢 Normal | -0.020 |  |
| 2026-12-05 12:01:34 | Moraketiya (Walawe Ganga) | 1.72 | 🟢 Normal | 0.000 |  |
| 2026-12-05 12:01:33 | Thalgahagoda (Nilwala Ganga) | 1.50 | 🟡 Alert | -0.011 |  |
| 2026-12-05 12:01:24 | Moragaswewa (Deduru Oya) | 2.45 | 🟢 Normal | 0.038 | 🔺 Rising |
| 2026-12-05 12:01:10 | Siyambalanduwa (Heda Oya) | 1.02 | 🟢 Normal | 0.000 |  |
| 2026-12-05 12:00:53 | Horowpothana (Yan Oya) | 3.12 | 🟢 Normal | -0.023 |  |
| 2026-12-05 12:00:26 | Kuda Oya (Kirindi Oya) | 1.56 | 🟢 Normal | 0.000 |  |
| 2026-12-05 11:30:05 | Moragaswewa (Deduru Oya) | 2.43 | 🟢 Normal | 0.038 | 🔺 Rising |

## Latest by Station

*⌛ = Latest measurement is older than **24 hours**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-05 12:01:33 | Thalgahagoda (Nilwala Ganga) | 1.50 | 🟡 Alert | -0.011 |  |
| 2026-12-05 12:02:24 | Kalawellawa (Millakanda) (Kalu Ganga) | 5.06 | 🟡 Alert | -0.033 |  |
| 2026-12-05 12:05:05 | Manampitiya (Mahaweli Ganga) | 2.48 | 🟢 Normal | 0.101 | 🔺 Rising |
| 2026-12-05 12:02:52 | Thawalama (Gin Ganga) | 2.25 | 🟢 Normal | 0.072 | 🔺 Rising |
| 2026-12-05 12:02:40 | Holombuwa (Kelani Ganga) | 0.76 | 🟢 Normal | 0.042 | 🔺 Rising |
| 2026-12-05 12:03:11 | Thaldena (Mahaweli Ganga) | 1.16 | 🟢 Normal | 0.041 | 🔺 Rising |
| 2026-12-05 12:01:24 | Moragaswewa (Deduru Oya) | 2.45 | 🟢 Normal | 0.038 | 🔺 Rising |
| 2026-12-05 12:04:30 | Nagalagam Street (Kelani Ganga) | 0.61 | 🟢 Normal | 0.032 | 🔺 Rising |
| 2026-12-05 12:05:22 | Galgamuwa (Mee Oya) | 0.49 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-05 12:03:13 | Nawalapitiya (Mahaweli Ganga) | 1.16 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-05 12:03:13 | Glencourse (Kelani Ganga) | 9.97 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-05 12:04:42 | Putupaula (Kalu Ganga) | 1.21 | 🟢 Normal | 0.009 | 🔺 Rising |
| 2026-12-05 12:03:19 | Wellawaya (Kirindi Oya) | 1.13 | 🟢 Normal | 0.000 |  |
| 2026-12-05 12:01:47 | Yaka Wewa (Ma Oya) | 0.78 | 🟢 Normal | 0.000 |  |
| 2026-12-05 12:02:35 | Giriulla (Maha Oya) | 1.51 | 🟢 Normal | 0.000 |  |
| 2026-12-05 12:04:09 | Norwood (Kelani Ganga) | 0.79 | 🟢 Normal | 0.000 |  |
| 2026-12-05 12:05:14 | Deraniyagala (Kelani Ganga) | 0.48 | 🟢 Normal | 0.000 |  |
| 2026-12-05 12:01:34 | Moraketiya (Walawe Ganga) | 1.72 | 🟢 Normal | 0.000 |  |
| 2026-12-05 12:01:10 | Siyambalanduwa (Heda Oya) | 1.02 | 🟢 Normal | 0.000 |  |
| 2026-12-05 12:06:41 | Katharagama (Menik Ganga) | -0.04 | 🟢 Normal | 0.000 |  |
| 2026-12-05 12:02:48 | Urawa (Nilwala Ganga) | 0.88 | 🟢 Normal | 0.000 |  |
| 2026-12-05 12:00:26 | Kuda Oya (Kirindi Oya) | 1.56 | 🟢 Normal | 0.000 |  |
| 2026-12-05 12:03:57 | Nakkala (Kumbukkan Oya) | 1.41 | 🟢 Normal | -0.010 |  |
| 2026-12-05 12:04:39 | Badalgama (Maha Oya) | 2.77 | 🟢 Normal | -0.010 |  |
| 2026-12-05 12:02:39 | Hanwella (Kelani Ganga) | 1.80 | 🟢 Normal | -0.010 |  |
| 2026-12-05 12:08:07 | Peradeniya (Mahaweli Ganga) | 2.65 | 🟢 Normal | -0.019 |  |
| 2026-12-05 12:02:58 | Thanamalwila (Kirindi Oya) | 1.11 | 🟢 Normal | -0.020 |  |
| 2026-12-05 12:02:10 | Pitabeddara (Nilwala Ganga) | 1.46 | 🟢 Normal | -0.020 |  |
| 2026-12-05 12:01:36 | Dunamale (Aththanagalu Oya) | 2.08 | 🟢 Normal | -0.020 |  |
| 2026-12-05 12:06:14 | Baddegama (Gin Ganga) | 2.74 | 🟢 Normal | -0.021 |  |
| 2026-12-05 12:00:53 | Horowpothana (Yan Oya) | 3.12 | 🟢 Normal | -0.023 |  |
| 2026-12-05 12:01:52 | Kithulgala (Kelani Ganga) | 1.73 | 🟢 Normal | -0.023 |  |
| 2026-12-05 12:03:24 | Thanthirimale (Malwathu Oya) | 1.77 | 🟢 Normal | -0.029 |  |
| 2026-12-05 12:06:14 | Panadugama (Nilwala Ganga) | 4.69 | 🟢 Normal | -0.029 |  |
| 2026-12-05 12:02:17 | Ellagawa (Kalu Ganga) | 5.44 | 🟢 Normal | -0.040 |  |
| 2026-12-05 12:07:42 | Rathnapura (Kalu Ganga) | 1.57 | 🟢 Normal | -0.046 |  |
| 2026-12-05 12:03:57 | Weraganthota (Mahaweli Ganga) | -0.93 | 🟢 Normal | -0.061 |  |
| 2026-12-05 12:06:28 | Padiyathalawa (Maduru Oya) | 1.70 | 🟢 Normal | -0.092 |  |
| 2026-12-05 12:07:43 | Magura (Kalu Ganga) | 3.28 | 🟢 Normal | -0.142 |  |

## River Water Level Charts by Station

### Thalgahagoda (Nilwala Ganga)

![Thalgahagoda](images/stations/thalgahagoda.png)

### Kalawellawa (Millakanda) (Kalu Ganga)

![Kalawellawa (Millakanda)](images/stations/kalawellawa-(millakanda).png)

### Manampitiya (Mahaweli Ganga)

![Manampitiya](images/stations/manampitiya.png)

### Thawalama (Gin Ganga)

![Thawalama](images/stations/thawalama.png)

### Holombuwa (Kelani Ganga)

![Holombuwa](images/stations/holombuwa.png)

### Thaldena (Mahaweli Ganga)

![Thaldena](images/stations/thaldena.png)

### Moragaswewa (Deduru Oya)

![Moragaswewa](images/stations/moragaswewa.png)

### Nagalagam Street (Kelani Ganga)

![Nagalagam Street](images/stations/nagalagam-street.png)

### Galgamuwa (Mee Oya)

![Galgamuwa](images/stations/galgamuwa.png)

### Nawalapitiya (Mahaweli Ganga)

![Nawalapitiya](images/stations/nawalapitiya.png)

### Glencourse (Kelani Ganga)

![Glencourse](images/stations/glencourse.png)

### Putupaula (Kalu Ganga)

![Putupaula](images/stations/putupaula.png)

### Wellawaya (Kirindi Oya)

![Wellawaya](images/stations/wellawaya.png)

### Yaka Wewa (Ma Oya)

![Yaka Wewa](images/stations/yaka-wewa.png)

### Giriulla (Maha Oya)

![Giriulla](images/stations/giriulla.png)

### Norwood (Kelani Ganga)

![Norwood](images/stations/norwood.png)

### Deraniyagala (Kelani Ganga)

![Deraniyagala](images/stations/deraniyagala.png)

### Moraketiya (Walawe Ganga)

![Moraketiya](images/stations/moraketiya.png)

### Siyambalanduwa (Heda Oya)

![Siyambalanduwa](images/stations/siyambalanduwa.png)

### Katharagama (Menik Ganga)

![Katharagama](images/stations/katharagama.png)

### Urawa (Nilwala Ganga)

![Urawa](images/stations/urawa.png)

### Kuda Oya (Kirindi Oya)

![Kuda Oya](images/stations/kuda-oya.png)

### Nakkala (Kumbukkan Oya)

![Nakkala](images/stations/nakkala.png)

### Badalgama (Maha Oya)

![Badalgama](images/stations/badalgama.png)

### Hanwella (Kelani Ganga)

![Hanwella](images/stations/hanwella.png)

### Peradeniya (Mahaweli Ganga)

![Peradeniya](images/stations/peradeniya.png)

### Thanamalwila (Kirindi Oya)

![Thanamalwila](images/stations/thanamalwila.png)

### Pitabeddara (Nilwala Ganga)

![Pitabeddara](images/stations/pitabeddara.png)

### Dunamale (Aththanagalu Oya)

![Dunamale](images/stations/dunamale.png)

### Baddegama (Gin Ganga)

![Baddegama](images/stations/baddegama.png)

### Horowpothana (Yan Oya)

![Horowpothana](images/stations/horowpothana.png)

### Kithulgala (Kelani Ganga)

![Kithulgala](images/stations/kithulgala.png)

### Thanthirimale (Malwathu Oya)

![Thanthirimale](images/stations/thanthirimale.png)

### Panadugama (Nilwala Ganga)

![Panadugama](images/stations/panadugama.png)

### Ellagawa (Kalu Ganga)

![Ellagawa](images/stations/ellagawa.png)

### Rathnapura (Kalu Ganga)

![Rathnapura](images/stations/rathnapura.png)

### Weraganthota (Mahaweli Ganga)

![Weraganthota](images/stations/weraganthota.png)

### Padiyathalawa (Maduru Oya)

![Padiyathalawa](images/stations/padiyathalawa.png)

### Magura (Kalu Ganga)

![Magura](images/stations/magura.png)

![Maintainer](https://img.shields.io/badge/maintainer-nuuuwan-red)
![MadeWith](https://img.shields.io/badge/made_with-python-blue)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)