# lk_irrigation 🇱🇰

![Status: Live](https://img.shields.io/badge/status-live-brightgreen)
![LastUpdated](https://img.shields.io/badge/last_updated-2026--12--12_23:33:39-green)

Realtime Data about *River Water Levels* in Sri Lanka, from the [Irrigation Deptartment](https://www.irrigation.gov.lk)'s [Hydrology and Disaster Management](https://www.irrigation.gov.lk/web/index.php?option=com_content&view=article&id=27&Itemid=128&lang=en) Division.

- [Complete Dataset](data/rwlds) with **340,898 measurements** from **39** stations.
- [Scrape and load logic](src/lk_irrigation/rwld/RiverWaterLevelDataLoadMixin.py)
- [Original Data source](https://www.arcgis.com/apps/dashboards/2cffe83c9ff5497d97375498bdf3ff38)

🇱🇰 River water alerts: 🟡 Thanthirimale — Alert
Source: Sri Lanka Irrigation Department https://www.irrigation.gov.lk
Repo: https://github.com/nuuuwan/lk_irrigation
## River Water Level Map

![River Water Level Map](images/map.png)

## Latest measurements

*There were **22** measurements in the last **1 hour**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-12 23:33:39 | Thalgahagoda (Nilwala Ganga) | 0.62 | 🟢 Normal | -0.021 |  |
| 2026-12-12 23:33:32 | Thanamalwila (Kirindi Oya) | 0.92 | 🟢 Normal | 0.000 |  |
| 2026-12-12 23:20:25 | Ellagawa (Kalu Ganga) | 5.45 | 🟢 Normal | 0.039 | 🔺 Rising |
| 2026-12-12 23:13:17 | Thaldena (Mahaweli Ganga) | 1.53 | 🟢 Normal | -0.224 |  |
| 2026-12-12 23:12:19 | Katharagama (Menik Ganga) | 0.70 | 🟢 Normal | -0.060 |  |
| 2026-12-12 23:07:33 | Nagalagam Street (Kelani Ganga) | 0.30 | 🟢 Normal | 0.031 | 🔺 Rising |
| 2026-12-12 23:07:08 | Holombuwa (Kelani Ganga) | 0.76 | 🟢 Normal | 0.000 |  |
| 2026-12-12 23:06:46 | Baddegama (Gin Ganga) | 1.28 | 🟢 Normal | 0.000 |  |
| 2026-12-12 23:06:44 | Putupaula (Kalu Ganga) | 0.45 | 🟢 Normal | -0.056 |  |
| 2026-12-12 23:05:42 | Magura (Kalu Ganga) | 2.67 | 🟢 Normal | 0.276 | 🔺 Rising |
| 2026-12-12 23:05:24 | Manampitiya (Mahaweli Ganga) | 2.98 | 🟢 Normal | 0.100 | 🔺 Rising |
| 2026-12-12 23:05:09 | Thawalama (Gin Ganga) | 1.66 | 🟢 Normal | 0.022 | 🔺 Rising |
| 2026-12-12 23:05:07 | Padiyathalawa (Maduru Oya) | 2.10 | 🟢 Normal | 0.096 | 🔺 Rising |
| 2026-12-12 23:04:56 | Urawa (Nilwala Ganga) | 0.76 | 🟢 Normal | 0.000 |  |
| 2026-12-12 23:04:55 | Rathnapura (Kalu Ganga) | 2.76 | 🟢 Normal | -0.073 |  |
| 2026-12-12 23:04:46 | Peradeniya (Mahaweli Ganga) | 3.52 | 🟢 Normal | 0.047 | 🔺 Rising |
| 2026-12-12 23:03:56 | Deraniyagala (Kelani Ganga) | 0.95 | 🟢 Normal | -0.090 |  |
| 2026-12-12 23:03:53 | Pitabeddara (Nilwala Ganga) | 1.05 | 🟢 Normal | 0.000 |  |
| 2026-12-12 23:03:46 | Norwood (Kelani Ganga) | 1.09 | 🟢 Normal | 0.088 | 🔺 Rising |
| 2026-12-12 23:03:31 | Badalgama (Maha Oya) | 2.90 | 🟢 Normal | -0.010 |  |
| 2026-12-12 23:03:04 | Moragaswewa (Deduru Oya) | 1.34 | 🟢 Normal | 0.000 |  |
| 2026-12-12 23:02:48 | Giriulla (Maha Oya) | 1.68 | 🟢 Normal | 0.000 |  |

## Latest by Station

*⌛ = Latest measurement is older than **24 hours**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-12 18:00:44 | Thanthirimale (Malwathu Oya) | 6.00 | 🟡 Alert | -0.071 |  |
| 2026-12-12 23:05:42 | Magura (Kalu Ganga) | 2.67 | 🟢 Normal | 0.276 | 🔺 Rising |
| 2026-12-12 23:02:11 | Hanwella (Kelani Ganga) | 2.32 | 🟢 Normal | 0.226 | 🔺 Rising |
| 2026-12-12 23:00:33 | Nakkala (Kumbukkan Oya) | 2.33 | 🟢 Normal | 0.205 | 🔺 Rising |
| 2026-12-12 23:05:24 | Manampitiya (Mahaweli Ganga) | 2.98 | 🟢 Normal | 0.100 | 🔺 Rising |
| 2026-12-12 23:05:07 | Padiyathalawa (Maduru Oya) | 2.10 | 🟢 Normal | 0.096 | 🔺 Rising |
| 2026-12-12 23:03:46 | Norwood (Kelani Ganga) | 1.09 | 🟢 Normal | 0.088 | 🔺 Rising |
| 2026-12-12 23:01:58 | Glencourse (Kelani Ganga) | 10.97 | 🟢 Normal | 0.061 | 🔺 Rising |
| 2026-12-12 23:04:46 | Peradeniya (Mahaweli Ganga) | 3.52 | 🟢 Normal | 0.047 | 🔺 Rising |
| 2026-12-12 23:20:25 | Ellagawa (Kalu Ganga) | 5.45 | 🟢 Normal | 0.039 | 🔺 Rising |
| 2026-12-12 23:07:33 | Nagalagam Street (Kelani Ganga) | 0.30 | 🟢 Normal | 0.031 | 🔺 Rising |
| 2026-12-12 23:05:09 | Thawalama (Gin Ganga) | 1.66 | 🟢 Normal | 0.022 | 🔺 Rising |
| 2026-12-12 22:03:06 | Panadugama (Nilwala Ganga) | 3.46 | 🟢 Normal | 0.011 | 🔺 Rising |
| 2026-12-12 22:02:49 | Moraketiya (Walawe Ganga) | 1.70 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-12 18:06:44 | Weraganthota (Mahaweli Ganga) | -0.02 | 🟢 Normal | 0.000 |  |
| 2026-12-12 23:03:04 | Moragaswewa (Deduru Oya) | 1.34 | 🟢 Normal | 0.000 |  |
| 2026-12-12 23:01:43 | Yaka Wewa (Ma Oya) | 0.58 | 🟢 Normal | 0.000 |  |
| 2026-12-12 23:02:48 | Giriulla (Maha Oya) | 1.68 | 🟢 Normal | 0.000 |  |
| 2026-12-12 23:00:23 | Horowpothana (Yan Oya) | 2.40 | 🟢 Normal | 0.000 |  |
| 2026-12-12 18:02:42 | Galgamuwa (Mee Oya) | 0.35 | 🟢 Normal | 0.000 |  |
| 2026-12-12 23:03:53 | Pitabeddara (Nilwala Ganga) | 1.05 | 🟢 Normal | 0.000 |  |
| 2026-12-12 23:06:46 | Baddegama (Gin Ganga) | 1.28 | 🟢 Normal | 0.000 |  |
| 2026-12-12 22:02:55 | Dunamale (Aththanagalu Oya) | 1.32 | 🟢 Normal | 0.000 |  |
| 2026-12-12 23:07:08 | Holombuwa (Kelani Ganga) | 0.76 | 🟢 Normal | 0.000 |  |
| 2026-12-12 23:04:56 | Urawa (Nilwala Ganga) | 0.76 | 🟢 Normal | 0.000 |  |
| 2026-12-12 23:33:32 | Thanamalwila (Kirindi Oya) | 0.92 | 🟢 Normal | 0.000 |  |
| 2026-12-12 23:01:12 | Kuda Oya (Kirindi Oya) | 1.55 | 🟢 Normal | -0.010 |  |
| 2026-12-12 23:03:31 | Badalgama (Maha Oya) | 2.90 | 🟢 Normal | -0.010 |  |
| 2026-12-12 22:03:35 | Kalawellawa (Millakanda) (Kalu Ganga) | 2.16 | 🟢 Normal | -0.019 |  |
| 2026-12-12 23:01:10 | Kithulgala (Kelani Ganga) | 1.85 | 🟢 Normal | -0.020 |  |
| 2026-12-12 23:33:39 | Thalgahagoda (Nilwala Ganga) | 0.62 | 🟢 Normal | -0.021 |  |
| 2026-12-12 23:06:44 | Putupaula (Kalu Ganga) | 0.45 | 🟢 Normal | -0.056 |  |
| 2026-12-12 23:01:06 | Wellawaya (Kirindi Oya) | 1.30 | 🟢 Normal | -0.060 |  |
| 2026-12-12 23:12:19 | Katharagama (Menik Ganga) | 0.70 | 🟢 Normal | -0.060 |  |
| 2026-12-12 23:02:29 | Siyambalanduwa (Heda Oya) | 1.80 | 🟢 Normal | -0.060 |  |
| 2026-12-12 23:02:36 | Nawalapitiya (Mahaweli Ganga) | 1.61 | 🟢 Normal | -0.061 |  |
| 2026-12-12 23:04:55 | Rathnapura (Kalu Ganga) | 2.76 | 🟢 Normal | -0.073 |  |
| 2026-12-12 23:03:56 | Deraniyagala (Kelani Ganga) | 0.95 | 🟢 Normal | -0.090 |  |
| 2026-12-12 23:13:17 | Thaldena (Mahaweli Ganga) | 1.53 | 🟢 Normal | -0.224 |  |

## River Water Level Charts by Station

### Thanthirimale (Malwathu Oya)

![Thanthirimale](images/stations/thanthirimale.png)

### Magura (Kalu Ganga)

![Magura](images/stations/magura.png)

### Hanwella (Kelani Ganga)

![Hanwella](images/stations/hanwella.png)

### Nakkala (Kumbukkan Oya)

![Nakkala](images/stations/nakkala.png)

### Manampitiya (Mahaweli Ganga)

![Manampitiya](images/stations/manampitiya.png)

### Padiyathalawa (Maduru Oya)

![Padiyathalawa](images/stations/padiyathalawa.png)

### Norwood (Kelani Ganga)

![Norwood](images/stations/norwood.png)

### Glencourse (Kelani Ganga)

![Glencourse](images/stations/glencourse.png)

### Peradeniya (Mahaweli Ganga)

![Peradeniya](images/stations/peradeniya.png)

### Ellagawa (Kalu Ganga)

![Ellagawa](images/stations/ellagawa.png)

### Nagalagam Street (Kelani Ganga)

![Nagalagam Street](images/stations/nagalagam-street.png)

### Thawalama (Gin Ganga)

![Thawalama](images/stations/thawalama.png)

### Panadugama (Nilwala Ganga)

![Panadugama](images/stations/panadugama.png)

### Moraketiya (Walawe Ganga)

![Moraketiya](images/stations/moraketiya.png)

### Weraganthota (Mahaweli Ganga)

![Weraganthota](images/stations/weraganthota.png)

### Moragaswewa (Deduru Oya)

![Moragaswewa](images/stations/moragaswewa.png)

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

### Baddegama (Gin Ganga)

![Baddegama](images/stations/baddegama.png)

### Dunamale (Aththanagalu Oya)

![Dunamale](images/stations/dunamale.png)

### Holombuwa (Kelani Ganga)

![Holombuwa](images/stations/holombuwa.png)

### Urawa (Nilwala Ganga)

![Urawa](images/stations/urawa.png)

### Thanamalwila (Kirindi Oya)

![Thanamalwila](images/stations/thanamalwila.png)

### Kuda Oya (Kirindi Oya)

![Kuda Oya](images/stations/kuda-oya.png)

### Badalgama (Maha Oya)

![Badalgama](images/stations/badalgama.png)

### Kalawellawa (Millakanda) (Kalu Ganga)

![Kalawellawa (Millakanda)](images/stations/kalawellawa-(millakanda).png)

### Kithulgala (Kelani Ganga)

![Kithulgala](images/stations/kithulgala.png)

### Thalgahagoda (Nilwala Ganga)

![Thalgahagoda](images/stations/thalgahagoda.png)

### Putupaula (Kalu Ganga)

![Putupaula](images/stations/putupaula.png)

### Wellawaya (Kirindi Oya)

![Wellawaya](images/stations/wellawaya.png)

### Katharagama (Menik Ganga)

![Katharagama](images/stations/katharagama.png)

### Siyambalanduwa (Heda Oya)

![Siyambalanduwa](images/stations/siyambalanduwa.png)

### Nawalapitiya (Mahaweli Ganga)

![Nawalapitiya](images/stations/nawalapitiya.png)

### Rathnapura (Kalu Ganga)

![Rathnapura](images/stations/rathnapura.png)

### Deraniyagala (Kelani Ganga)

![Deraniyagala](images/stations/deraniyagala.png)

### Thaldena (Mahaweli Ganga)

![Thaldena](images/stations/thaldena.png)

![Maintainer](https://img.shields.io/badge/maintainer-nuuuwan-red)
![MadeWith](https://img.shields.io/badge/made_with-python-blue)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)