# lk_irrigation 🇱🇰

![Status: Live](https://img.shields.io/badge/status-live-brightgreen)
![LastUpdated](https://img.shields.io/badge/last_updated-2026--12--06_03:19:53-green)

Realtime Data about *River Water Levels* in Sri Lanka, from the [Irrigation Deptartment](https://www.irrigation.gov.lk)'s [Hydrology and Disaster Management](https://www.irrigation.gov.lk/web/index.php?option=com_content&view=article&id=27&Itemid=128&lang=en) Division.

- [Complete Dataset](data/rwlds) with **334,765 measurements** from **39** stations.
- [Scrape and load logic](src/lk_irrigation/rwld/RiverWaterLevelDataLoadMixin.py)
- [Original Data source](https://www.arcgis.com/apps/dashboards/2cffe83c9ff5497d97375498bdf3ff38)

🇱🇰 River water alerts: 🟡 Manampitiya — Alert; 🟡 Thalgahagoda — Alert
Source: Sri Lanka Irrigation Department https://www.irrigation.gov.lk
Repo: https://github.com/nuuuwan/lk_irrigation
## River Water Level Map

![River Water Level Map](images/map.png)

## Latest measurements

*There were **33** measurements in the last **1 hour**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-06 03:19:53 | Panadugama (Nilwala Ganga) | 4.99 | 🟢 Normal | -0.038 |  |
| 2026-12-06 03:18:33 | Thalgahagoda (Nilwala Ganga) | 1.50 | 🟡 Alert | 0.000 |  |
| 2026-12-06 03:10:29 | Baddegama (Gin Ganga) | 2.47 | 🟢 Normal | 0.000 |  |
| 2026-12-06 03:10:07 | Baddegama (Gin Ganga) | 2.47 | 🟢 Normal | 0.000 |  |
| 2026-12-06 03:07:45 | Kithulgala (Kelani Ganga) | 1.57 | 🟢 Normal | -0.080 |  |
| 2026-12-06 03:07:43 | Norwood (Kelani Ganga) | 0.86 | 🟢 Normal | 0.019 | 🔺 Rising |
| 2026-12-06 03:07:05 | Ellagawa (Kalu Ganga) | 5.08 | 🟢 Normal | -0.022 |  |
| 2026-12-06 03:06:55 | Peradeniya (Mahaweli Ganga) | 2.87 | 🟢 Normal | -0.104 |  |
| 2026-12-06 03:06:25 | Holombuwa (Kelani Ganga) | 0.80 | 🟢 Normal | 0.000 |  |
| 2026-12-06 03:06:13 | Urawa (Nilwala Ganga) | 1.08 | 🟢 Normal | -0.022 |  |
| 2026-12-06 03:06:04 | Manampitiya (Mahaweli Ganga) | 3.60 | 🟡 Alert | 0.097 | 🔺 Rising |
| 2026-12-06 03:05:36 | Hanwella (Kelani Ganga) | 1.76 | 🟢 Normal | 0.000 |  |
| 2026-12-06 03:05:23 | Nagalagam Street (Kelani Ganga) | 0.64 | 🟢 Normal | -0.029 |  |
| 2026-12-06 03:04:57 | Badalgama (Maha Oya) | 3.00 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-06 03:04:52 | Giriulla (Maha Oya) | 1.81 | 🟢 Normal | -0.010 |  |
| 2026-12-06 03:04:51 | Nawalapitiya (Mahaweli Ganga) | 1.22 | 🟢 Normal | 0.000 |  |
| 2026-12-06 03:04:46 | Deraniyagala (Kelani Ganga) | 0.37 | 🟢 Normal | -0.261 |  |
| 2026-12-06 03:04:20 | Pitabeddara (Nilwala Ganga) | 1.84 | 🟢 Normal | -0.019 |  |
| 2026-12-06 03:03:52 | Wellawaya (Kirindi Oya) | 1.13 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-06 03:03:44 | Kalawellawa (Millakanda) (Kalu Ganga) | 4.54 | 🟢 Normal | -0.060 |  |
| 2026-12-06 03:03:28 | Padiyathalawa (Maduru Oya) | 2.90 | 🟢 Normal | 11.401 | 🔺 Rising |
| 2026-12-06 03:03:26 | Katharagama (Menik Ganga) | -0.04 | 🟢 Normal | 0.000 |  |
| 2026-12-06 03:03:24 | Thanamalwila (Kirindi Oya) | 1.12 | 🟢 Normal | 0.000 |  |
| 2026-12-06 03:03:20 | Moraketiya (Walawe Ganga) | 1.75 | 🟢 Normal | 0.000 |  |
| 2026-12-06 03:03:06 | Glencourse (Kelani Ganga) | 9.97 | 🟢 Normal | -0.010 |  |
| 2026-12-06 03:02:07 | Thawalama (Gin Ganga) | 2.23 | 🟢 Normal | -0.053 |  |
| 2026-12-06 03:02:01 | Siyambalanduwa (Heda Oya) | 1.02 | 🟢 Normal | -0.011 |  |
| 2026-12-06 03:01:56 | Moragaswewa (Deduru Oya) | 4.12 | 🟢 Normal | 0.071 | 🔺 Rising |
| 2026-12-06 03:01:47 | Yaka Wewa (Ma Oya) | 0.78 | 🟢 Normal | 0.000 |  |
| 2026-12-06 03:01:29 | Kuda Oya (Kirindi Oya) | 1.57 | 🟢 Normal | 0.000 |  |
| 2026-12-06 03:01:16 | Horowpothana (Yan Oya) | 4.12 | 🟢 Normal | 0.073 | 🔺 Rising |
| 2026-12-06 03:01:14 | Nakkala (Kumbukkan Oya) | 1.74 | 🟢 Normal | -0.072 |  |
| 2026-12-06 03:00:34 | Thaldena (Mahaweli Ganga) | 1.03 | 🟢 Normal | -0.051 |  |

## Latest by Station

*⌛ = Latest measurement is older than **24 hours**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-06 03:06:04 | Manampitiya (Mahaweli Ganga) | 3.60 | 🟡 Alert | 0.097 | 🔺 Rising |
| 2026-12-06 03:18:33 | Thalgahagoda (Nilwala Ganga) | 1.50 | 🟡 Alert | 0.000 |  |
| 2026-12-06 03:03:28 | Padiyathalawa (Maduru Oya) | 2.90 | 🟢 Normal | 11.401 | 🔺 Rising |
| 2026-12-05 18:04:04 | Weraganthota (Mahaweli Ganga) | -0.45 | 🟢 Normal | 1.410 | 🔺 Rising |
| 2026-12-06 03:01:16 | Horowpothana (Yan Oya) | 4.12 | 🟢 Normal | 0.073 | 🔺 Rising |
| 2026-12-06 03:01:56 | Moragaswewa (Deduru Oya) | 4.12 | 🟢 Normal | 0.071 | 🔺 Rising |
| 2026-12-06 03:07:43 | Norwood (Kelani Ganga) | 0.86 | 🟢 Normal | 0.019 | 🔺 Rising |
| 2026-12-06 03:03:52 | Wellawaya (Kirindi Oya) | 1.13 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-06 03:04:57 | Badalgama (Maha Oya) | 3.00 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-06 03:04:51 | Nawalapitiya (Mahaweli Ganga) | 1.22 | 🟢 Normal | 0.000 |  |
| 2026-12-06 03:01:47 | Yaka Wewa (Ma Oya) | 0.78 | 🟢 Normal | 0.000 |  |
| 2026-12-05 18:09:42 | Galgamuwa (Mee Oya) | 0.51 | 🟢 Normal | 0.000 |  |
| 2026-12-06 03:05:36 | Hanwella (Kelani Ganga) | 1.76 | 🟢 Normal | 0.000 |  |
| 2026-12-06 03:10:29 | Baddegama (Gin Ganga) | 2.47 | 🟢 Normal | 0.000 |  |
| 2026-12-06 03:03:20 | Moraketiya (Walawe Ganga) | 1.75 | 🟢 Normal | 0.000 |  |
| 2026-12-06 02:12:44 | Dunamale (Aththanagalu Oya) | 1.99 | 🟢 Normal | 0.000 |  |
| 2026-12-06 03:03:26 | Katharagama (Menik Ganga) | -0.04 | 🟢 Normal | 0.000 |  |
| 2026-12-06 03:06:25 | Holombuwa (Kelani Ganga) | 0.80 | 🟢 Normal | 0.000 |  |
| 2026-12-06 02:14:58 | Rathnapura (Kalu Ganga) | 1.57 | 🟢 Normal | 0.000 |  |
| 2026-12-05 18:05:19 | Thanthirimale (Malwathu Oya) | 1.73 | 🟢 Normal | 0.000 |  |
| 2026-12-06 03:01:29 | Kuda Oya (Kirindi Oya) | 1.57 | 🟢 Normal | 0.000 |  |
| 2026-12-06 03:03:24 | Thanamalwila (Kirindi Oya) | 1.12 | 🟢 Normal | 0.000 |  |
| 2026-12-06 03:04:52 | Giriulla (Maha Oya) | 1.81 | 🟢 Normal | -0.010 |  |
| 2026-12-06 03:03:06 | Glencourse (Kelani Ganga) | 9.97 | 🟢 Normal | -0.010 |  |
| 2026-12-06 03:02:01 | Siyambalanduwa (Heda Oya) | 1.02 | 🟢 Normal | -0.011 |  |
| 2026-12-06 01:13:29 | Putupaula (Kalu Ganga) | 1.22 | 🟢 Normal | -0.018 |  |
| 2026-12-06 03:04:20 | Pitabeddara (Nilwala Ganga) | 1.84 | 🟢 Normal | -0.019 |  |
| 2026-12-06 03:07:05 | Ellagawa (Kalu Ganga) | 5.08 | 🟢 Normal | -0.022 |  |
| 2026-12-06 03:06:13 | Urawa (Nilwala Ganga) | 1.08 | 🟢 Normal | -0.022 |  |
| 2026-12-06 03:05:23 | Nagalagam Street (Kelani Ganga) | 0.64 | 🟢 Normal | -0.029 |  |
| 2026-12-06 03:19:53 | Panadugama (Nilwala Ganga) | 4.99 | 🟢 Normal | -0.038 |  |
| 2026-12-06 01:06:12 | Magura (Kalu Ganga) | 2.26 | 🟢 Normal | -0.044 |  |
| 2026-12-06 03:00:34 | Thaldena (Mahaweli Ganga) | 1.03 | 🟢 Normal | -0.051 |  |
| 2026-12-06 03:02:07 | Thawalama (Gin Ganga) | 2.23 | 🟢 Normal | -0.053 |  |
| 2026-12-06 03:03:44 | Kalawellawa (Millakanda) (Kalu Ganga) | 4.54 | 🟢 Normal | -0.060 |  |
| 2026-12-06 03:01:14 | Nakkala (Kumbukkan Oya) | 1.74 | 🟢 Normal | -0.072 |  |
| 2026-12-06 03:07:45 | Kithulgala (Kelani Ganga) | 1.57 | 🟢 Normal | -0.080 |  |
| 2026-12-06 03:06:55 | Peradeniya (Mahaweli Ganga) | 2.87 | 🟢 Normal | -0.104 |  |
| 2026-12-06 03:04:46 | Deraniyagala (Kelani Ganga) | 0.37 | 🟢 Normal | -0.261 |  |

## River Water Level Charts by Station

### Manampitiya (Mahaweli Ganga)

![Manampitiya](images/stations/manampitiya.png)

### Thalgahagoda (Nilwala Ganga)

![Thalgahagoda](images/stations/thalgahagoda.png)

### Padiyathalawa (Maduru Oya)

![Padiyathalawa](images/stations/padiyathalawa.png)

### Weraganthota (Mahaweli Ganga)

![Weraganthota](images/stations/weraganthota.png)

### Horowpothana (Yan Oya)

![Horowpothana](images/stations/horowpothana.png)

### Moragaswewa (Deduru Oya)

![Moragaswewa](images/stations/moragaswewa.png)

### Norwood (Kelani Ganga)

![Norwood](images/stations/norwood.png)

### Wellawaya (Kirindi Oya)

![Wellawaya](images/stations/wellawaya.png)

### Badalgama (Maha Oya)

![Badalgama](images/stations/badalgama.png)

### Nawalapitiya (Mahaweli Ganga)

![Nawalapitiya](images/stations/nawalapitiya.png)

### Yaka Wewa (Ma Oya)

![Yaka Wewa](images/stations/yaka-wewa.png)

### Galgamuwa (Mee Oya)

![Galgamuwa](images/stations/galgamuwa.png)

### Hanwella (Kelani Ganga)

![Hanwella](images/stations/hanwella.png)

### Baddegama (Gin Ganga)

![Baddegama](images/stations/baddegama.png)

### Moraketiya (Walawe Ganga)

![Moraketiya](images/stations/moraketiya.png)

### Dunamale (Aththanagalu Oya)

![Dunamale](images/stations/dunamale.png)

### Katharagama (Menik Ganga)

![Katharagama](images/stations/katharagama.png)

### Holombuwa (Kelani Ganga)

![Holombuwa](images/stations/holombuwa.png)

### Rathnapura (Kalu Ganga)

![Rathnapura](images/stations/rathnapura.png)

### Thanthirimale (Malwathu Oya)

![Thanthirimale](images/stations/thanthirimale.png)

### Kuda Oya (Kirindi Oya)

![Kuda Oya](images/stations/kuda-oya.png)

### Thanamalwila (Kirindi Oya)

![Thanamalwila](images/stations/thanamalwila.png)

### Giriulla (Maha Oya)

![Giriulla](images/stations/giriulla.png)

### Glencourse (Kelani Ganga)

![Glencourse](images/stations/glencourse.png)

### Siyambalanduwa (Heda Oya)

![Siyambalanduwa](images/stations/siyambalanduwa.png)

### Putupaula (Kalu Ganga)

![Putupaula](images/stations/putupaula.png)

### Pitabeddara (Nilwala Ganga)

![Pitabeddara](images/stations/pitabeddara.png)

### Ellagawa (Kalu Ganga)

![Ellagawa](images/stations/ellagawa.png)

### Urawa (Nilwala Ganga)

![Urawa](images/stations/urawa.png)

### Nagalagam Street (Kelani Ganga)

![Nagalagam Street](images/stations/nagalagam-street.png)

### Panadugama (Nilwala Ganga)

![Panadugama](images/stations/panadugama.png)

### Magura (Kalu Ganga)

![Magura](images/stations/magura.png)

### Thaldena (Mahaweli Ganga)

![Thaldena](images/stations/thaldena.png)

### Thawalama (Gin Ganga)

![Thawalama](images/stations/thawalama.png)

### Kalawellawa (Millakanda) (Kalu Ganga)

![Kalawellawa (Millakanda)](images/stations/kalawellawa-(millakanda).png)

### Nakkala (Kumbukkan Oya)

![Nakkala](images/stations/nakkala.png)

### Kithulgala (Kelani Ganga)

![Kithulgala](images/stations/kithulgala.png)

### Peradeniya (Mahaweli Ganga)

![Peradeniya](images/stations/peradeniya.png)

### Deraniyagala (Kelani Ganga)

![Deraniyagala](images/stations/deraniyagala.png)

![Maintainer](https://img.shields.io/badge/maintainer-nuuuwan-red)
![MadeWith](https://img.shields.io/badge/made_with-python-blue)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)