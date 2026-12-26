# lk_irrigation 🇱🇰

![Status: Live](https://img.shields.io/badge/status-live-brightgreen)
![LastUpdated](https://img.shields.io/badge/last_updated-2026--12--26_13:17:59-green)

Realtime Data about *River Water Levels* in Sri Lanka, from the [Irrigation Deptartment](https://www.irrigation.gov.lk)'s [Hydrology and Disaster Management](https://www.irrigation.gov.lk/web/index.php?option=com_content&view=article&id=27&Itemid=128&lang=en) Division.

- [Complete Dataset](data/rwlds) with **353,080 measurements** from **39** stations.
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
| 2026-12-26 13:17:59 | Baddegama (Gin Ganga) | 2.10 | 🟢 Normal | -0.032 |  |
| 2026-12-26 13:16:19 | Moragaswewa (Deduru Oya) | 1.15 | 🟢 Normal | 0.000 |  |
| 2026-12-26 13:12:05 | Kuda Oya (Kirindi Oya) | 1.43 | 🟢 Normal | -0.009 |  |
| 2026-12-26 13:08:57 | Dunamale (Aththanagalu Oya) | 0.89 | 🟢 Normal | 0.000 |  |
| 2026-12-26 13:08:05 | Moraketiya (Walawe Ganga) | 1.70 | 🟢 Normal | 0.000 |  |
| 2026-12-26 13:07:55 | Badalgama (Maha Oya) | 2.45 | 🟢 Normal | -0.009 |  |
| 2026-12-26 13:07:40 | Peradeniya (Mahaweli Ganga) | 1.90 | 🟢 Normal | -0.018 |  |
| 2026-12-26 13:07:17 | Kalawellawa (Millakanda) (Kalu Ganga) | 3.40 | 🟢 Normal | -0.039 |  |
| 2026-12-26 13:07:07 | Thaldena (Mahaweli Ganga) | 1.04 | 🟢 Normal | -0.028 |  |
| 2026-12-26 13:07:03 | Horowpothana (Yan Oya) | 2.21 | 🟢 Normal | -0.009 |  |
| 2026-12-26 13:06:10 | Nagalagam Street (Kelani Ganga) | 0.34 | 🟢 Normal | 0.085 | 🔺 Rising |
| 2026-12-26 13:05:53 | Thawalama (Gin Ganga) | 1.76 | 🟢 Normal | 0.000 |  |
| 2026-12-26 13:05:42 | Hanwella (Kelani Ganga) | 0.88 | 🟢 Normal | -0.010 |  |
| 2026-12-26 13:05:42 | Putupaula (Kalu Ganga) | 0.41 | 🟢 Normal | -0.028 |  |
| 2026-12-26 13:04:56 | Holombuwa (Kelani Ganga) | 0.50 | 🟢 Normal | -0.010 |  |
| 2026-12-26 13:04:31 | Manampitiya (Mahaweli Ganga) | 3.81 | 🟡 Alert | -0.068 |  |
| 2026-12-26 13:03:55 | Norwood (Kelani Ganga) | 0.68 | 🟢 Normal | 0.000 |  |
| 2026-12-26 13:03:47 | Giriulla (Maha Oya) | 1.27 | 🟢 Normal | 0.000 |  |
| 2026-12-26 13:03:40 | Pitabeddara (Nilwala Ganga) | 1.16 | 🟢 Normal | -0.010 |  |
| 2026-12-26 13:03:36 | Padiyathalawa (Maduru Oya) | 1.50 | 🟢 Normal | 0.000 |  |
| 2026-12-26 13:03:32 | Katharagama (Menik Ganga) | 0.31 | 🟢 Normal | 0.000 |  |
| 2026-12-26 13:03:24 | Nawalapitiya (Mahaweli Ganga) | 1.04 | 🟢 Normal | 0.000 |  |
| 2026-12-26 13:03:15 | Magura (Kalu Ganga) | 2.07 | 🟢 Normal | -0.052 |  |
| 2026-12-26 13:02:42 | Panadugama (Nilwala Ganga) | 4.33 | 🟢 Normal | 0.000 |  |
| 2026-12-26 13:02:35 | Moragaswewa (Deduru Oya) | 1.15 | 🟢 Normal | 0.000 |  |
| 2026-12-26 13:02:29 | Siyambalanduwa (Heda Oya) | 2.08 | 🟢 Normal | -0.094 |  |
| 2026-12-26 13:02:20 | Deraniyagala (Kelani Ganga) | 0.41 | 🟢 Normal | -0.010 |  |
| 2026-12-26 13:02:15 | Kithulgala (Kelani Ganga) | 1.43 | 🟢 Normal | -0.020 |  |
| 2026-12-26 13:02:01 | Glencourse (Kelani Ganga) | 9.08 | 🟢 Normal | -0.020 |  |
| 2026-12-26 13:01:55 | Thalgahagoda (Nilwala Ganga) | 1.00 | 🟢 Normal | -0.013 |  |
| 2026-12-26 13:01:51 | Wellawaya (Kirindi Oya) | 1.28 | 🟢 Normal | 0.000 |  |
| 2026-12-26 13:01:41 | Ellagawa (Kalu Ganga) | 5.20 | 🟢 Normal | -0.040 |  |
| 2026-12-26 13:01:39 | Yaka Wewa (Ma Oya) | 0.55 | 🟢 Normal | 0.000 |  |
| 2026-12-26 13:01:39 | Rathnapura (Kalu Ganga) | 1.44 | 🟢 Normal | -0.069 |  |
| 2026-12-26 13:01:12 | Thanamalwila (Kirindi Oya) | 1.39 | 🟢 Normal | -0.010 |  |
| 2026-12-26 13:01:07 | Weraganthota (Mahaweli Ganga) | -0.60 | 🟢 Normal | -0.342 |  |
| 2026-12-26 13:00:32 | Thanthirimale (Malwathu Oya) | 1.16 | 🟢 Normal | 0.000 |  |
| 2026-12-26 13:00:22 | Galgamuwa (Mee Oya) | 0.26 | 🟢 Normal | 0.000 |  |
| 2026-12-26 13:00:06 | Nakkala (Kumbukkan Oya) | 1.64 | 🟢 Normal | -0.021 |  |

## Latest by Station

*⌛ = Latest measurement is older than **24 hours**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-26 13:04:31 | Manampitiya (Mahaweli Ganga) | 3.81 | 🟡 Alert | -0.068 |  |
| 2026-12-26 13:06:10 | Nagalagam Street (Kelani Ganga) | 0.34 | 🟢 Normal | 0.085 | 🔺 Rising |
| 2026-12-26 13:01:51 | Wellawaya (Kirindi Oya) | 1.28 | 🟢 Normal | 0.000 |  |
| 2026-12-26 13:16:19 | Moragaswewa (Deduru Oya) | 1.15 | 🟢 Normal | 0.000 |  |
| 2026-12-26 13:03:24 | Nawalapitiya (Mahaweli Ganga) | 1.04 | 🟢 Normal | 0.000 |  |
| 2026-12-26 13:01:39 | Yaka Wewa (Ma Oya) | 0.55 | 🟢 Normal | 0.000 |  |
| 2026-12-26 13:03:47 | Giriulla (Maha Oya) | 1.27 | 🟢 Normal | 0.000 |  |
| 2026-12-26 13:00:22 | Galgamuwa (Mee Oya) | 0.26 | 🟢 Normal | 0.000 |  |
| 2026-12-26 13:03:55 | Norwood (Kelani Ganga) | 0.68 | 🟢 Normal | 0.000 |  |
| 2026-12-26 13:02:42 | Panadugama (Nilwala Ganga) | 4.33 | 🟢 Normal | 0.000 |  |
| 2026-12-26 13:03:36 | Padiyathalawa (Maduru Oya) | 1.50 | 🟢 Normal | 0.000 |  |
| 2026-12-26 13:08:05 | Moraketiya (Walawe Ganga) | 1.70 | 🟢 Normal | 0.000 |  |
| 2026-12-26 13:08:57 | Dunamale (Aththanagalu Oya) | 0.89 | 🟢 Normal | 0.000 |  |
| 2026-12-26 13:03:32 | Katharagama (Menik Ganga) | 0.31 | 🟢 Normal | 0.000 |  |
| 2026-12-26 13:00:32 | Thanthirimale (Malwathu Oya) | 1.16 | 🟢 Normal | 0.000 |  |
| 2026-12-26 13:05:53 | Thawalama (Gin Ganga) | 1.76 | 🟢 Normal | 0.000 |  |
| 2026-12-26 13:12:05 | Kuda Oya (Kirindi Oya) | 1.43 | 🟢 Normal | -0.009 |  |
| 2026-12-26 13:07:03 | Horowpothana (Yan Oya) | 2.21 | 🟢 Normal | -0.009 |  |
| 2026-12-26 13:07:55 | Badalgama (Maha Oya) | 2.45 | 🟢 Normal | -0.009 |  |
| 2026-12-26 13:05:42 | Hanwella (Kelani Ganga) | 0.88 | 🟢 Normal | -0.010 |  |
| 2026-12-26 13:02:20 | Deraniyagala (Kelani Ganga) | 0.41 | 🟢 Normal | -0.010 |  |
| 2026-12-26 13:03:40 | Pitabeddara (Nilwala Ganga) | 1.16 | 🟢 Normal | -0.010 |  |
| 2026-12-26 13:01:12 | Thanamalwila (Kirindi Oya) | 1.39 | 🟢 Normal | -0.010 |  |
| 2026-12-26 13:04:56 | Holombuwa (Kelani Ganga) | 0.50 | 🟢 Normal | -0.010 |  |
| 2026-12-26 13:01:55 | Thalgahagoda (Nilwala Ganga) | 1.00 | 🟢 Normal | -0.013 |  |
| 2026-12-26 13:07:40 | Peradeniya (Mahaweli Ganga) | 1.90 | 🟢 Normal | -0.018 |  |
| 2026-12-26 13:02:15 | Kithulgala (Kelani Ganga) | 1.43 | 🟢 Normal | -0.020 |  |
| 2026-12-26 13:02:01 | Glencourse (Kelani Ganga) | 9.08 | 🟢 Normal | -0.020 |  |
| 2026-12-26 13:00:06 | Nakkala (Kumbukkan Oya) | 1.64 | 🟢 Normal | -0.021 |  |
| 2026-12-26 12:05:06 | Urawa (Nilwala Ganga) | 0.84 | 🟢 Normal | -0.026 |  |
| 2026-12-26 13:07:07 | Thaldena (Mahaweli Ganga) | 1.04 | 🟢 Normal | -0.028 |  |
| 2026-12-26 13:05:42 | Putupaula (Kalu Ganga) | 0.41 | 🟢 Normal | -0.028 |  |
| 2026-12-26 13:17:59 | Baddegama (Gin Ganga) | 2.10 | 🟢 Normal | -0.032 |  |
| 2026-12-26 13:07:17 | Kalawellawa (Millakanda) (Kalu Ganga) | 3.40 | 🟢 Normal | -0.039 |  |
| 2026-12-26 13:01:41 | Ellagawa (Kalu Ganga) | 5.20 | 🟢 Normal | -0.040 |  |
| 2026-12-26 13:03:15 | Magura (Kalu Ganga) | 2.07 | 🟢 Normal | -0.052 |  |
| 2026-12-26 13:01:39 | Rathnapura (Kalu Ganga) | 1.44 | 🟢 Normal | -0.069 |  |
| 2026-12-26 13:02:29 | Siyambalanduwa (Heda Oya) | 2.08 | 🟢 Normal | -0.094 |  |
| 2026-12-26 13:01:07 | Weraganthota (Mahaweli Ganga) | -0.60 | 🟢 Normal | -0.342 |  |

## River Water Level Charts by Station

### Manampitiya (Mahaweli Ganga)

![Manampitiya](images/stations/manampitiya.png)

### Nagalagam Street (Kelani Ganga)

![Nagalagam Street](images/stations/nagalagam-street.png)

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

### Galgamuwa (Mee Oya)

![Galgamuwa](images/stations/galgamuwa.png)

### Norwood (Kelani Ganga)

![Norwood](images/stations/norwood.png)

### Panadugama (Nilwala Ganga)

![Panadugama](images/stations/panadugama.png)

### Padiyathalawa (Maduru Oya)

![Padiyathalawa](images/stations/padiyathalawa.png)

### Moraketiya (Walawe Ganga)

![Moraketiya](images/stations/moraketiya.png)

### Dunamale (Aththanagalu Oya)

![Dunamale](images/stations/dunamale.png)

### Katharagama (Menik Ganga)

![Katharagama](images/stations/katharagama.png)

### Thanthirimale (Malwathu Oya)

![Thanthirimale](images/stations/thanthirimale.png)

### Thawalama (Gin Ganga)

![Thawalama](images/stations/thawalama.png)

### Kuda Oya (Kirindi Oya)

![Kuda Oya](images/stations/kuda-oya.png)

### Horowpothana (Yan Oya)

![Horowpothana](images/stations/horowpothana.png)

### Badalgama (Maha Oya)

![Badalgama](images/stations/badalgama.png)

### Hanwella (Kelani Ganga)

![Hanwella](images/stations/hanwella.png)

### Deraniyagala (Kelani Ganga)

![Deraniyagala](images/stations/deraniyagala.png)

### Pitabeddara (Nilwala Ganga)

![Pitabeddara](images/stations/pitabeddara.png)

### Thanamalwila (Kirindi Oya)

![Thanamalwila](images/stations/thanamalwila.png)

### Holombuwa (Kelani Ganga)

![Holombuwa](images/stations/holombuwa.png)

### Thalgahagoda (Nilwala Ganga)

![Thalgahagoda](images/stations/thalgahagoda.png)

### Peradeniya (Mahaweli Ganga)

![Peradeniya](images/stations/peradeniya.png)

### Kithulgala (Kelani Ganga)

![Kithulgala](images/stations/kithulgala.png)

### Glencourse (Kelani Ganga)

![Glencourse](images/stations/glencourse.png)

### Nakkala (Kumbukkan Oya)

![Nakkala](images/stations/nakkala.png)

### Urawa (Nilwala Ganga)

![Urawa](images/stations/urawa.png)

### Thaldena (Mahaweli Ganga)

![Thaldena](images/stations/thaldena.png)

### Putupaula (Kalu Ganga)

![Putupaula](images/stations/putupaula.png)

### Baddegama (Gin Ganga)

![Baddegama](images/stations/baddegama.png)

### Kalawellawa (Millakanda) (Kalu Ganga)

![Kalawellawa (Millakanda)](images/stations/kalawellawa-(millakanda).png)

### Ellagawa (Kalu Ganga)

![Ellagawa](images/stations/ellagawa.png)

### Magura (Kalu Ganga)

![Magura](images/stations/magura.png)

### Rathnapura (Kalu Ganga)

![Rathnapura](images/stations/rathnapura.png)

### Siyambalanduwa (Heda Oya)

![Siyambalanduwa](images/stations/siyambalanduwa.png)

### Weraganthota (Mahaweli Ganga)

![Weraganthota](images/stations/weraganthota.png)

![Maintainer](https://img.shields.io/badge/maintainer-nuuuwan-red)
![MadeWith](https://img.shields.io/badge/made_with-python-blue)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)