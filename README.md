# lk_irrigation 🇱🇰

![Status: Live](https://img.shields.io/badge/status-live-brightgreen)
![LastUpdated](https://img.shields.io/badge/last_updated-2026--12--17_20:03:11-green)

Realtime Data about *River Water Levels* in Sri Lanka, from the [Irrigation Deptartment](https://www.irrigation.gov.lk)'s [Hydrology and Disaster Management](https://www.irrigation.gov.lk/web/index.php?option=com_content&view=article&id=27&Itemid=128&lang=en) Division.

- [Complete Dataset](data/rwlds) with **345,258 measurements** from **39** stations.
- [Scrape and load logic](src/lk_irrigation/rwld/RiverWaterLevelDataLoadMixin.py)
- [Original Data source](https://www.arcgis.com/apps/dashboards/2cffe83c9ff5497d97375498bdf3ff38)

🇱🇰 River water alerts: No active alerts.
Source: Sri Lanka Irrigation Department https://www.irrigation.gov.lk
Repo: https://github.com/nuuuwan/lk_irrigation
## River Water Level Map

![River Water Level Map](images/map.png)

## Latest measurements

*There were **20** measurements in the last **1 hour**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-17 20:03:11 | Glencourse (Kelani Ganga) | 9.93 | 🟢 Normal | 0.000 |  |
| 2026-12-17 20:03:05 | Kuda Oya (Kirindi Oya) | 1.51 | 🟢 Normal | 0.000 |  |
| 2026-12-17 20:02:43 | Kalawellawa (Millakanda) (Kalu Ganga) | 2.22 | 🟢 Normal | -6.353 |  |
| 2026-12-17 20:02:33 | Dunamale (Aththanagalu Oya) | 1.80 | 🟢 Normal | -1.525 |  |
| 2026-12-17 20:02:26 | Kalawellawa (Millakanda) (Kalu Ganga) | 2.25 | 🟢 Normal | -6.353 |  |
| 2026-12-17 20:02:22 | Deraniyagala (Kelani Ganga) | 0.73 | 🟢 Normal | 0.040 | 🔺 Rising |
| 2026-12-17 20:02:12 | Hanwella (Kelani Ganga) | 1.72 | 🟢 Normal | -0.020 |  |
| 2026-12-17 20:02:10 | Nakkala (Kumbukkan Oya) | 1.23 | 🟢 Normal | 0.000 |  |
| 2026-12-17 20:02:05 | Pitabeddara (Nilwala Ganga) | 0.99 | 🟢 Normal | 0.000 |  |
| 2026-12-17 20:01:56 | Kithulgala (Kelani Ganga) | 1.83 | 🟢 Normal | -0.221 |  |
| 2026-12-17 20:01:55 | Moragaswewa (Deduru Oya) | 1.30 | 🟢 Normal | -0.010 |  |
| 2026-12-17 20:01:49 | Yaka Wewa (Ma Oya) | 0.57 | 🟢 Normal | 0.000 |  |
| 2026-12-17 20:01:34 | Nawalapitiya (Mahaweli Ganga) | 1.14 | 🟢 Normal | 0.000 |  |
| 2026-12-17 20:01:23 | Wellawaya (Kirindi Oya) | 1.05 | 🟢 Normal | 0.030 | 🔺 Rising |
| 2026-12-17 20:01:00 | Thalgahagoda (Nilwala Ganga) | 0.56 | 🟢 Normal | 0.036 | 🔺 Rising |
| 2026-12-17 20:01:00 | Thanamalwila (Kirindi Oya) | 1.08 | 🟢 Normal | 0.000 |  |
| 2026-12-17 20:00:44 | Peradeniya (Mahaweli Ganga) | 2.86 | 🟢 Normal | 0.063 | 🔺 Rising |
| 2026-12-17 20:00:13 | Magura (Kalu Ganga) | 1.46 | 🟢 Normal | 0.000 |  |
| 2026-12-17 19:25:37 | Glencourse (Kelani Ganga) | 9.93 | 🟢 Normal | 0.000 |  |
| 2026-12-17 19:22:25 | Dunamale (Aththanagalu Oya) | 2.82 | 🟢 Normal | -1.525 |  |

## Latest by Station

*⌛ = Latest measurement is older than **24 hours**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-17 18:02:48 | Weraganthota (Mahaweli Ganga) | 0.14 | 🟢 Normal | 1.382 | 🔺 Rising |
| 2026-12-17 20:00:44 | Peradeniya (Mahaweli Ganga) | 2.86 | 🟢 Normal | 0.063 | 🔺 Rising |
| 2026-12-17 20:02:22 | Deraniyagala (Kelani Ganga) | 0.73 | 🟢 Normal | 0.040 | 🔺 Rising |
| 2026-12-17 20:01:00 | Thalgahagoda (Nilwala Ganga) | 0.56 | 🟢 Normal | 0.036 | 🔺 Rising |
| 2026-12-17 20:01:23 | Wellawaya (Kirindi Oya) | 1.05 | 🟢 Normal | 0.030 | 🔺 Rising |
| 2026-12-17 19:06:02 | Nagalagam Street (Kelani Ganga) | 0.52 | 🟢 Normal | 0.028 | 🔺 Rising |
| 2026-12-17 19:02:48 | Putupaula (Kalu Ganga) | 0.69 | 🟢 Normal | 0.019 | 🔺 Rising |
| 2026-12-17 20:02:10 | Nakkala (Kumbukkan Oya) | 1.23 | 🟢 Normal | 0.000 |  |
| 2026-12-17 20:01:34 | Nawalapitiya (Mahaweli Ganga) | 1.14 | 🟢 Normal | 0.000 |  |
| 2026-12-17 20:01:49 | Yaka Wewa (Ma Oya) | 0.57 | 🟢 Normal | 0.000 |  |
| 2026-12-17 19:20:38 | Horowpothana (Yan Oya) | 2.17 | 🟢 Normal | 0.000 |  |
| 2026-12-17 20:00:13 | Magura (Kalu Ganga) | 1.46 | 🟢 Normal | 0.000 |  |
| 2026-12-17 20:02:05 | Pitabeddara (Nilwala Ganga) | 0.99 | 🟢 Normal | 0.000 |  |
| 2026-12-17 19:06:12 | Baddegama (Gin Ganga) | 1.28 | 🟢 Normal | 0.000 |  |
| 2026-12-17 19:07:05 | Padiyathalawa (Maduru Oya) | 0.97 | 🟢 Normal | 0.000 |  |
| 2026-12-17 20:03:11 | Glencourse (Kelani Ganga) | 9.93 | 🟢 Normal | 0.000 |  |
| 2026-12-17 19:04:02 | Moraketiya (Walawe Ganga) | 1.70 | 🟢 Normal | 0.000 |  |
| 2026-12-17 19:01:13 | Siyambalanduwa (Heda Oya) | 0.88 | 🟢 Normal | 0.000 |  |
| 2026-12-17 19:03:15 | Katharagama (Menik Ganga) | 0.44 | 🟢 Normal | 0.000 |  |
| 2026-12-17 19:05:51 | Badalgama (Maha Oya) | 2.78 | 🟢 Normal | 0.000 |  |
| 2026-12-17 19:10:26 | Holombuwa (Kelani Ganga) | 0.66 | 🟢 Normal | 0.000 |  |
| 2026-12-17 19:04:17 | Rathnapura (Kalu Ganga) | 1.47 | 🟢 Normal | 0.000 |  |
| 2026-12-17 18:01:30 | Thanthirimale (Malwathu Oya) | 2.10 | 🟢 Normal | 0.000 |  |
| 2026-12-17 19:12:36 | Urawa (Nilwala Ganga) | 0.89 | 🟢 Normal | 0.000 |  |
| 2026-12-17 20:03:05 | Kuda Oya (Kirindi Oya) | 1.51 | 🟢 Normal | 0.000 |  |
| 2026-12-17 20:01:00 | Thanamalwila (Kirindi Oya) | 1.08 | 🟢 Normal | 0.000 |  |
| 2026-12-17 19:08:24 | Thaldena (Mahaweli Ganga) | 0.74 | 🟢 Normal | -0.009 |  |
| 2026-12-17 19:06:42 | Thawalama (Gin Ganga) | 1.56 | 🟢 Normal | -0.009 |  |
| 2026-12-17 19:04:01 | Giriulla (Maha Oya) | 1.53 | 🟢 Normal | -0.010 |  |
| 2026-12-17 19:03:34 | Norwood (Kelani Ganga) | 0.77 | 🟢 Normal | -0.010 |  |
| 2026-12-17 20:01:55 | Moragaswewa (Deduru Oya) | 1.30 | 🟢 Normal | -0.010 |  |
| 2026-12-17 19:02:12 | Ellagawa (Kalu Ganga) | 5.13 | 🟢 Normal | -0.010 |  |
| 2026-12-17 18:02:45 | Galgamuwa (Mee Oya) | 0.95 | 🟢 Normal | -0.020 |  |
| 2026-12-17 20:02:12 | Hanwella (Kelani Ganga) | 1.72 | 🟢 Normal | -0.020 |  |
| 2026-12-17 19:04:37 | Panadugama (Nilwala Ganga) | 3.30 | 🟢 Normal | -0.022 |  |
| 2026-12-17 19:02:32 | Manampitiya (Mahaweli Ganga) | 2.43 | 🟢 Normal | -0.049 |  |
| 2026-12-17 20:01:56 | Kithulgala (Kelani Ganga) | 1.83 | 🟢 Normal | -0.221 |  |
| 2026-12-17 20:02:33 | Dunamale (Aththanagalu Oya) | 1.80 | 🟢 Normal | -1.525 |  |
| 2026-12-17 20:02:43 | Kalawellawa (Millakanda) (Kalu Ganga) | 2.22 | 🟢 Normal | -6.353 |  |

## River Water Level Charts by Station

### Weraganthota (Mahaweli Ganga)

![Weraganthota](images/stations/weraganthota.png)

### Peradeniya (Mahaweli Ganga)

![Peradeniya](images/stations/peradeniya.png)

### Deraniyagala (Kelani Ganga)

![Deraniyagala](images/stations/deraniyagala.png)

### Thalgahagoda (Nilwala Ganga)

![Thalgahagoda](images/stations/thalgahagoda.png)

### Wellawaya (Kirindi Oya)

![Wellawaya](images/stations/wellawaya.png)

### Nagalagam Street (Kelani Ganga)

![Nagalagam Street](images/stations/nagalagam-street.png)

### Putupaula (Kalu Ganga)

![Putupaula](images/stations/putupaula.png)

### Nakkala (Kumbukkan Oya)

![Nakkala](images/stations/nakkala.png)

### Nawalapitiya (Mahaweli Ganga)

![Nawalapitiya](images/stations/nawalapitiya.png)

### Yaka Wewa (Ma Oya)

![Yaka Wewa](images/stations/yaka-wewa.png)

### Horowpothana (Yan Oya)

![Horowpothana](images/stations/horowpothana.png)

### Magura (Kalu Ganga)

![Magura](images/stations/magura.png)

### Pitabeddara (Nilwala Ganga)

![Pitabeddara](images/stations/pitabeddara.png)

### Baddegama (Gin Ganga)

![Baddegama](images/stations/baddegama.png)

### Padiyathalawa (Maduru Oya)

![Padiyathalawa](images/stations/padiyathalawa.png)

### Glencourse (Kelani Ganga)

![Glencourse](images/stations/glencourse.png)

### Moraketiya (Walawe Ganga)

![Moraketiya](images/stations/moraketiya.png)

### Siyambalanduwa (Heda Oya)

![Siyambalanduwa](images/stations/siyambalanduwa.png)

### Katharagama (Menik Ganga)

![Katharagama](images/stations/katharagama.png)

### Badalgama (Maha Oya)

![Badalgama](images/stations/badalgama.png)

### Holombuwa (Kelani Ganga)

![Holombuwa](images/stations/holombuwa.png)

### Rathnapura (Kalu Ganga)

![Rathnapura](images/stations/rathnapura.png)

### Thanthirimale (Malwathu Oya)

![Thanthirimale](images/stations/thanthirimale.png)

### Urawa (Nilwala Ganga)

![Urawa](images/stations/urawa.png)

### Kuda Oya (Kirindi Oya)

![Kuda Oya](images/stations/kuda-oya.png)

### Thanamalwila (Kirindi Oya)

![Thanamalwila](images/stations/thanamalwila.png)

### Thaldena (Mahaweli Ganga)

![Thaldena](images/stations/thaldena.png)

### Thawalama (Gin Ganga)

![Thawalama](images/stations/thawalama.png)

### Giriulla (Maha Oya)

![Giriulla](images/stations/giriulla.png)

### Norwood (Kelani Ganga)

![Norwood](images/stations/norwood.png)

### Moragaswewa (Deduru Oya)

![Moragaswewa](images/stations/moragaswewa.png)

### Ellagawa (Kalu Ganga)

![Ellagawa](images/stations/ellagawa.png)

### Galgamuwa (Mee Oya)

![Galgamuwa](images/stations/galgamuwa.png)

### Hanwella (Kelani Ganga)

![Hanwella](images/stations/hanwella.png)

### Panadugama (Nilwala Ganga)

![Panadugama](images/stations/panadugama.png)

### Manampitiya (Mahaweli Ganga)

![Manampitiya](images/stations/manampitiya.png)

### Kithulgala (Kelani Ganga)

![Kithulgala](images/stations/kithulgala.png)

### Dunamale (Aththanagalu Oya)

![Dunamale](images/stations/dunamale.png)

### Kalawellawa (Millakanda) (Kalu Ganga)

![Kalawellawa (Millakanda)](images/stations/kalawellawa-(millakanda).png)

![Maintainer](https://img.shields.io/badge/maintainer-nuuuwan-red)
![MadeWith](https://img.shields.io/badge/made_with-python-blue)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)