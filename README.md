# lk_irrigation 🇱🇰

![Status: Live](https://img.shields.io/badge/status-live-brightgreen)
![LastUpdated](https://img.shields.io/badge/last_updated-2026--12--14_00:24:16-green)

Realtime Data about *River Water Levels* in Sri Lanka, from the [Irrigation Deptartment](https://www.irrigation.gov.lk)'s [Hydrology and Disaster Management](https://www.irrigation.gov.lk/web/index.php?option=com_content&view=article&id=27&Itemid=128&lang=en) Division.

- [Complete Dataset](data/rwlds) with **341,841 measurements** from **39** stations.
- [Scrape and load logic](src/lk_irrigation/rwld/RiverWaterLevelDataLoadMixin.py)
- [Original Data source](https://www.arcgis.com/apps/dashboards/2cffe83c9ff5497d97375498bdf3ff38)

🇱🇰 River water alerts: 🟡 Manampitiya — Alert
Source: Sri Lanka Irrigation Department https://www.irrigation.gov.lk
Repo: https://github.com/nuuuwan/lk_irrigation
## River Water Level Map

![River Water Level Map](images/map.png)

## Latest measurements

*There were **39** measurements in the last **1 hour**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-14 00:24:16 | Urawa (Nilwala Ganga) | 0.85 | 🟢 Normal | 5.400 | 🔺 Rising |
| 2026-12-14 00:23:56 | Urawa (Nilwala Ganga) | 0.82 | 🟢 Normal | 5.400 | 🔺 Rising |
| 2026-12-14 00:23:17 | Nagalagam Street (Kelani Ganga) | 0.27 | 🟢 Normal | 0.782 | 🔺 Rising |
| 2026-12-14 00:20:31 | Rathnapura (Kalu Ganga) | 2.55 | 🟢 Normal | -0.024 |  |
| 2026-12-14 00:19:05 | Ellagawa (Kalu Ganga) | 5.44 | 🟢 Normal | 0.034 | 🔺 Rising |
| 2026-12-14 00:07:55 | Katharagama (Menik Ganga) | -0.02 | 🟢 Normal | 0.000 |  |
| 2026-12-14 00:07:42 | Norwood (Kelani Ganga) | 0.93 | 🟢 Normal | -0.009 |  |
| 2026-12-14 00:07:31 | Thanamalwila (Kirindi Oya) | 0.99 | 🟢 Normal | 0.000 |  |
| 2026-12-14 00:06:55 | Hanwella (Kelani Ganga) | 2.06 | 🟢 Normal | 0.047 | 🔺 Rising |
| 2026-12-14 00:06:52 | Baddegama (Gin Ganga) | 1.20 | 🟢 Normal | -0.020 |  |
| 2026-12-14 00:06:37 | Peradeniya (Mahaweli Ganga) | 3.78 | 🟢 Normal | 0.146 | 🔺 Rising |
| 2026-12-14 00:06:30 | Manampitiya (Mahaweli Ganga) | 3.67 | 🟡 Alert | -0.074 |  |
| 2026-12-14 00:06:02 | Thanamalwila (Kirindi Oya) | 0.99 | 🟢 Normal | 0.000 |  |
| 2026-12-14 00:05:37 | Badalgama (Maha Oya) | 3.05 | 🟢 Normal | 0.000 |  |
| 2026-12-14 00:05:27 | Kithulgala (Kelani Ganga) | 1.62 | 🟢 Normal | -0.076 |  |
| 2026-12-14 00:05:02 | Putupaula (Kalu Ganga) | 0.53 | 🟢 Normal | 0.032 | 🔺 Rising |
| 2026-12-14 00:05:00 | Holombuwa (Kelani Ganga) | 0.90 | 🟢 Normal | -0.034 |  |
| 2026-12-14 00:04:44 | Kalawellawa (Millakanda) (Kalu Ganga) | 2.84 | 🟢 Normal | 0.029 | 🔺 Rising |
| 2026-12-14 00:04:20 | Nawalapitiya (Mahaweli Ganga) | 1.45 | 🟢 Normal | -0.042 |  |
| 2026-12-14 00:04:12 | Wellawaya (Kirindi Oya) | 1.06 | 🟢 Normal | -0.056 |  |
| 2026-12-14 00:03:33 | Giriulla (Maha Oya) | 1.88 | 🟢 Normal | 0.020 | 🔺 Rising |
| 2026-12-14 00:03:19 | Nakkala (Kumbukkan Oya) | 1.62 | 🟢 Normal | 0.000 |  |
| 2026-12-14 00:03:10 | Thawalama (Gin Ganga) | 1.81 | 🟢 Normal | -0.053 |  |
| 2026-12-14 00:03:08 | Panadugama (Nilwala Ganga) | 3.28 | 🟢 Normal | -0.014 |  |
| 2026-12-14 00:03:07 | Moraketiya (Walawe Ganga) | 1.08 | 🟢 Normal | 0.000 |  |
| 2026-12-14 00:03:03 | Kuda Oya (Kirindi Oya) | 1.53 | 🟢 Normal | 0.000 |  |
| 2026-12-14 00:03:02 | Thaldena (Mahaweli Ganga) | 1.14 | 🟢 Normal | -0.040 |  |
| 2026-12-14 00:03:01 | Yaka Wewa (Ma Oya) | 0.58 | 🟢 Normal | 0.000 |  |
| 2026-12-14 00:02:18 | Glencourse (Kelani Ganga) | 10.69 | 🟢 Normal | -0.020 |  |
| 2026-12-14 00:02:15 | Deraniyagala (Kelani Ganga) | 0.75 | 🟢 Normal | -0.050 |  |
| 2026-12-14 00:02:14 | Nagalagam Street (Kelani Ganga) | 0.00 | 🟢 Normal | 0.782 | 🔺 Rising |
| 2026-12-14 00:01:46 | Magura (Kalu Ganga) | 3.17 | 🟢 Normal | -0.051 |  |
| 2026-12-14 00:01:44 | Thalgahagoda (Nilwala Ganga) | 0.62 | 🟢 Normal | -0.038 |  |
| 2026-12-14 00:01:28 | Siyambalanduwa (Heda Oya) | 1.42 | 🟢 Normal | -0.010 |  |
| 2026-12-14 00:01:23 | Padiyathalawa (Maduru Oya) | 1.47 | 🟢 Normal | 0.020 | 🔺 Rising |
| 2026-12-14 00:01:19 | Dunamale (Aththanagalu Oya) | 1.29 | 🟢 Normal | 0.000 |  |
| 2026-12-14 00:00:58 | Nakkala (Kumbukkan Oya) | 1.62 | 🟢 Normal | 0.000 |  |
| 2026-12-14 00:00:56 | Pitabeddara (Nilwala Ganga) | 1.02 | 🟢 Normal | 0.000 |  |
| 2026-12-14 00:00:43 | Moragaswewa (Deduru Oya) | 4.08 | 🟢 Normal | 0.031 | 🔺 Rising |

## Latest by Station

*⌛ = Latest measurement is older than **24 hours**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-14 00:06:30 | Manampitiya (Mahaweli Ganga) | 3.67 | 🟡 Alert | -0.074 |  |
| 2026-12-14 00:24:16 | Urawa (Nilwala Ganga) | 0.85 | 🟢 Normal | 5.400 | 🔺 Rising |
| 2026-12-14 00:23:17 | Nagalagam Street (Kelani Ganga) | 0.27 | 🟢 Normal | 0.782 | 🔺 Rising |
| 2026-12-14 00:06:37 | Peradeniya (Mahaweli Ganga) | 3.78 | 🟢 Normal | 0.146 | 🔺 Rising |
| 2026-12-14 00:06:55 | Hanwella (Kelani Ganga) | 2.06 | 🟢 Normal | 0.047 | 🔺 Rising |
| 2026-12-13 18:04:09 | Galgamuwa (Mee Oya) | 1.12 | 🟢 Normal | 0.040 | 🔺 Rising |
| 2026-12-14 00:19:05 | Ellagawa (Kalu Ganga) | 5.44 | 🟢 Normal | 0.034 | 🔺 Rising |
| 2026-12-14 00:05:02 | Putupaula (Kalu Ganga) | 0.53 | 🟢 Normal | 0.032 | 🔺 Rising |
| 2026-12-14 00:00:43 | Moragaswewa (Deduru Oya) | 4.08 | 🟢 Normal | 0.031 | 🔺 Rising |
| 2026-12-14 00:04:44 | Kalawellawa (Millakanda) (Kalu Ganga) | 2.84 | 🟢 Normal | 0.029 | 🔺 Rising |
| 2026-12-13 18:04:03 | Weraganthota (Mahaweli Ganga) | -0.45 | 🟢 Normal | 0.029 | 🔺 Rising |
| 2026-12-14 00:01:23 | Padiyathalawa (Maduru Oya) | 1.47 | 🟢 Normal | 0.020 | 🔺 Rising |
| 2026-12-14 00:03:33 | Giriulla (Maha Oya) | 1.88 | 🟢 Normal | 0.020 | 🔺 Rising |
| 2026-12-14 00:03:19 | Nakkala (Kumbukkan Oya) | 1.62 | 🟢 Normal | 0.000 |  |
| 2026-12-14 00:03:01 | Yaka Wewa (Ma Oya) | 0.58 | 🟢 Normal | 0.000 |  |
| 2026-12-13 23:13:28 | Horowpothana (Yan Oya) | 2.40 | 🟢 Normal | 0.000 |  |
| 2026-12-14 00:00:56 | Pitabeddara (Nilwala Ganga) | 1.02 | 🟢 Normal | 0.000 |  |
| 2026-12-14 00:03:07 | Moraketiya (Walawe Ganga) | 1.08 | 🟢 Normal | 0.000 |  |
| 2026-12-14 00:01:19 | Dunamale (Aththanagalu Oya) | 1.29 | 🟢 Normal | 0.000 |  |
| 2026-12-14 00:07:55 | Katharagama (Menik Ganga) | -0.02 | 🟢 Normal | 0.000 |  |
| 2026-12-14 00:05:37 | Badalgama (Maha Oya) | 3.05 | 🟢 Normal | 0.000 |  |
| 2026-12-14 00:03:03 | Kuda Oya (Kirindi Oya) | 1.53 | 🟢 Normal | 0.000 |  |
| 2026-12-14 00:07:31 | Thanamalwila (Kirindi Oya) | 0.99 | 🟢 Normal | 0.000 |  |
| 2026-12-14 00:07:42 | Norwood (Kelani Ganga) | 0.93 | 🟢 Normal | -0.009 |  |
| 2026-12-14 00:01:28 | Siyambalanduwa (Heda Oya) | 1.42 | 🟢 Normal | -0.010 |  |
| 2026-12-14 00:03:08 | Panadugama (Nilwala Ganga) | 3.28 | 🟢 Normal | -0.014 |  |
| 2026-12-14 00:06:52 | Baddegama (Gin Ganga) | 1.20 | 🟢 Normal | -0.020 |  |
| 2026-12-14 00:02:18 | Glencourse (Kelani Ganga) | 10.69 | 🟢 Normal | -0.020 |  |
| 2026-12-14 00:20:31 | Rathnapura (Kalu Ganga) | 2.55 | 🟢 Normal | -0.024 |  |
| 2026-12-14 00:05:00 | Holombuwa (Kelani Ganga) | 0.90 | 🟢 Normal | -0.034 |  |
| 2026-12-14 00:01:44 | Thalgahagoda (Nilwala Ganga) | 0.62 | 🟢 Normal | -0.038 |  |
| 2026-12-14 00:03:02 | Thaldena (Mahaweli Ganga) | 1.14 | 🟢 Normal | -0.040 |  |
| 2026-12-13 18:02:28 | Thanthirimale (Malwathu Oya) | 2.60 | 🟢 Normal | -0.040 |  |
| 2026-12-14 00:04:20 | Nawalapitiya (Mahaweli Ganga) | 1.45 | 🟢 Normal | -0.042 |  |
| 2026-12-14 00:02:15 | Deraniyagala (Kelani Ganga) | 0.75 | 🟢 Normal | -0.050 |  |
| 2026-12-14 00:01:46 | Magura (Kalu Ganga) | 3.17 | 🟢 Normal | -0.051 |  |
| 2026-12-14 00:03:10 | Thawalama (Gin Ganga) | 1.81 | 🟢 Normal | -0.053 |  |
| 2026-12-14 00:04:12 | Wellawaya (Kirindi Oya) | 1.06 | 🟢 Normal | -0.056 |  |
| 2026-12-14 00:05:27 | Kithulgala (Kelani Ganga) | 1.62 | 🟢 Normal | -0.076 |  |

## River Water Level Charts by Station

### Manampitiya (Mahaweli Ganga)

![Manampitiya](images/stations/manampitiya.png)

### Urawa (Nilwala Ganga)

![Urawa](images/stations/urawa.png)

### Nagalagam Street (Kelani Ganga)

![Nagalagam Street](images/stations/nagalagam-street.png)

### Peradeniya (Mahaweli Ganga)

![Peradeniya](images/stations/peradeniya.png)

### Hanwella (Kelani Ganga)

![Hanwella](images/stations/hanwella.png)

### Galgamuwa (Mee Oya)

![Galgamuwa](images/stations/galgamuwa.png)

### Ellagawa (Kalu Ganga)

![Ellagawa](images/stations/ellagawa.png)

### Putupaula (Kalu Ganga)

![Putupaula](images/stations/putupaula.png)

### Moragaswewa (Deduru Oya)

![Moragaswewa](images/stations/moragaswewa.png)

### Kalawellawa (Millakanda) (Kalu Ganga)

![Kalawellawa (Millakanda)](images/stations/kalawellawa-(millakanda).png)

### Weraganthota (Mahaweli Ganga)

![Weraganthota](images/stations/weraganthota.png)

### Padiyathalawa (Maduru Oya)

![Padiyathalawa](images/stations/padiyathalawa.png)

### Giriulla (Maha Oya)

![Giriulla](images/stations/giriulla.png)

### Nakkala (Kumbukkan Oya)

![Nakkala](images/stations/nakkala.png)

### Yaka Wewa (Ma Oya)

![Yaka Wewa](images/stations/yaka-wewa.png)

### Horowpothana (Yan Oya)

![Horowpothana](images/stations/horowpothana.png)

### Pitabeddara (Nilwala Ganga)

![Pitabeddara](images/stations/pitabeddara.png)

### Moraketiya (Walawe Ganga)

![Moraketiya](images/stations/moraketiya.png)

### Dunamale (Aththanagalu Oya)

![Dunamale](images/stations/dunamale.png)

### Katharagama (Menik Ganga)

![Katharagama](images/stations/katharagama.png)

### Badalgama (Maha Oya)

![Badalgama](images/stations/badalgama.png)

### Kuda Oya (Kirindi Oya)

![Kuda Oya](images/stations/kuda-oya.png)

### Thanamalwila (Kirindi Oya)

![Thanamalwila](images/stations/thanamalwila.png)

### Norwood (Kelani Ganga)

![Norwood](images/stations/norwood.png)

### Siyambalanduwa (Heda Oya)

![Siyambalanduwa](images/stations/siyambalanduwa.png)

### Panadugama (Nilwala Ganga)

![Panadugama](images/stations/panadugama.png)

### Baddegama (Gin Ganga)

![Baddegama](images/stations/baddegama.png)

### Glencourse (Kelani Ganga)

![Glencourse](images/stations/glencourse.png)

### Rathnapura (Kalu Ganga)

![Rathnapura](images/stations/rathnapura.png)

### Holombuwa (Kelani Ganga)

![Holombuwa](images/stations/holombuwa.png)

### Thalgahagoda (Nilwala Ganga)

![Thalgahagoda](images/stations/thalgahagoda.png)

### Thaldena (Mahaweli Ganga)

![Thaldena](images/stations/thaldena.png)

### Thanthirimale (Malwathu Oya)

![Thanthirimale](images/stations/thanthirimale.png)

### Nawalapitiya (Mahaweli Ganga)

![Nawalapitiya](images/stations/nawalapitiya.png)

### Deraniyagala (Kelani Ganga)

![Deraniyagala](images/stations/deraniyagala.png)

### Magura (Kalu Ganga)

![Magura](images/stations/magura.png)

### Thawalama (Gin Ganga)

![Thawalama](images/stations/thawalama.png)

### Wellawaya (Kirindi Oya)

![Wellawaya](images/stations/wellawaya.png)

### Kithulgala (Kelani Ganga)

![Kithulgala](images/stations/kithulgala.png)

![Maintainer](https://img.shields.io/badge/maintainer-nuuuwan-red)
![MadeWith](https://img.shields.io/badge/made_with-python-blue)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)