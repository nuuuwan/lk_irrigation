# lk_irrigation 🇱🇰

![Status: Live](https://img.shields.io/badge/status-live-brightgreen)
![LastUpdated](https://img.shields.io/badge/last_updated-2026--12--04_08:17:10-green)

Realtime Data about *River Water Levels* in Sri Lanka, from the [Irrigation Deptartment](https://www.irrigation.gov.lk)'s [Hydrology and Disaster Management](https://www.irrigation.gov.lk/web/index.php?option=com_content&view=article&id=27&Itemid=128&lang=en) Division.

- [Complete Dataset](data/rwlds) with **333,163 measurements** from **39** stations.
- [Scrape and load logic](src/lk_irrigation/rwld/RiverWaterLevelDataLoadMixin.py)
- [Original Data source](https://www.arcgis.com/apps/dashboards/2cffe83c9ff5497d97375498bdf3ff38)

🇱🇰 River water alerts: 🟡 Thalgahagoda — Alert; 🟡 Kalawellawa (Millakanda) — Alert; 🟡 Panadugama — Alert; 🟡 Magura — Alert
Source: Sri Lanka Irrigation Department https://www.irrigation.gov.lk
Repo: https://github.com/nuuuwan/lk_irrigation
## River Water Level Map

![River Water Level Map](images/map.png)

## Latest measurements

*There were **37** measurements in the last **1 hour**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-04 08:17:10 | Katharagama (Menik Ganga) | -0.03 | 🟢 Normal | -0.008 |  |
| 2026-12-04 08:14:03 | Urawa (Nilwala Ganga) | 1.00 | 🟢 Normal | 0.000 |  |
| 2026-12-04 08:13:15 | Panadugama (Nilwala Ganga) | 5.08 | 🟡 Alert | -0.027 |  |
| 2026-12-04 08:12:02 | Thalgahagoda (Nilwala Ganga) | 1.53 | 🟡 Alert | 0.000 |  |
| 2026-12-04 08:10:00 | Badalgama (Maha Oya) | 3.24 | 🟢 Normal | -0.049 |  |
| 2026-12-04 08:09:33 | Magura (Kalu Ganga) | 5.45 | 🟡 Alert | -0.039 |  |
| 2026-12-04 08:08:13 | Glencourse (Kelani Ganga) | 10.54 | 🟢 Normal | -0.082 |  |
| 2026-12-04 08:06:37 | Baddegama (Gin Ganga) | 3.05 | 🟢 Normal | 0.037 | 🔺 Rising |
| 2026-12-04 08:06:35 | Deraniyagala (Kelani Ganga) | 0.67 | 🟢 Normal | -0.010 |  |
| 2026-12-04 08:05:18 | Galgamuwa (Mee Oya) | 0.62 | 🟢 Normal | -0.009 |  |
| 2026-12-04 08:04:58 | Holombuwa (Kelani Ganga) | 0.82 | 🟢 Normal | 0.000 |  |
| 2026-12-04 08:04:28 | Horowpothana (Yan Oya) | 3.76 | 🟢 Normal | 0.000 |  |
| 2026-12-04 08:04:20 | Manampitiya (Mahaweli Ganga) | 2.37 | 🟢 Normal | -0.060 |  |
| 2026-12-04 08:04:03 | Padiyathalawa (Maduru Oya) | 1.05 | 🟢 Normal | 0.052 | 🔺 Rising |
| 2026-12-04 08:03:51 | Moragaswewa (Deduru Oya) | 1.73 | 🟢 Normal | 0.019 | 🔺 Rising |
| 2026-12-04 08:03:49 | Hanwella (Kelani Ganga) | 2.77 | 🟢 Normal | -0.070 |  |
| 2026-12-04 08:03:24 | Ellagawa (Kalu Ganga) | 5.74 | 🟢 Normal | 0.000 |  |
| 2026-12-04 08:02:57 | Norwood (Kelani Ganga) | 0.80 | 🟢 Normal | -0.030 |  |
| 2026-12-04 08:02:49 | Nagalagam Street (Kelani Ganga) | 0.58 | 🟢 Normal | 0.033 | 🔺 Rising |
| 2026-12-04 08:02:49 | Putupaula (Kalu Ganga) | 1.38 | 🟢 Normal | 0.000 |  |
| 2026-12-04 08:02:46 | Nawalapitiya (Mahaweli Ganga) | 1.24 | 🟢 Normal | 0.000 |  |
| 2026-12-04 08:02:30 | Dunamale (Aththanagalu Oya) | 2.95 | 🟢 Normal | -0.049 |  |
| 2026-12-04 08:02:29 | Weraganthota (Mahaweli Ganga) | -1.65 | 🟢 Normal | 0.146 | 🔺 Rising |
| 2026-12-04 08:02:24 | Kalawellawa (Millakanda) (Kalu Ganga) | 5.27 | 🟡 Alert | -0.010 |  |
| 2026-12-04 08:02:18 | Giriulla (Maha Oya) | 1.98 | 🟢 Normal | -0.049 |  |
| 2026-12-04 08:02:06 | Kuda Oya (Kirindi Oya) | 1.63 | 🟢 Normal | 0.000 |  |
| 2026-12-04 08:01:41 | Pitabeddara (Nilwala Ganga) | 1.40 | 🟢 Normal | 0.668 | 🔺 Rising |
| 2026-12-04 08:01:40 | Kithulgala (Kelani Ganga) | 1.72 | 🟢 Normal | -0.281 |  |
| 2026-12-04 08:01:36 | Yaka Wewa (Ma Oya) | 1.10 | 🟢 Normal | 0.000 |  |
| 2026-12-04 08:01:32 | Thanamalwila (Kirindi Oya) | 1.42 | 🟢 Normal | 0.040 | 🔺 Rising |
| 2026-12-04 08:01:26 | Nakkala (Kumbukkan Oya) | 1.49 | 🟢 Normal | -0.060 |  |
| 2026-12-04 08:01:20 | Thanthirimale (Malwathu Oya) | 2.03 | 🟢 Normal | 0.000 |  |
| 2026-12-04 08:01:17 | Siyambalanduwa (Heda Oya) | 1.11 | 🟢 Normal | -0.041 |  |
| 2026-12-04 08:00:39 | Thaldena (Mahaweli Ganga) | 0.66 | 🟢 Normal | -0.021 |  |
| 2026-12-04 08:00:34 | Wellawaya (Kirindi Oya) | 1.41 | 🟢 Normal | 0.000 |  |
| 2026-12-04 08:00:12 | Moraketiya (Walawe Ganga) | 1.75 | 🟢 Normal | 0.080 | 🔺 Rising |
| 2026-12-04 08:00:08 | Peradeniya (Mahaweli Ganga) | 2.30 | 🟢 Normal | -0.062 |  |

## Latest by Station

*⌛ = Latest measurement is older than **24 hours**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-04 08:12:02 | Thalgahagoda (Nilwala Ganga) | 1.53 | 🟡 Alert | 0.000 |  |
| 2026-12-04 08:02:24 | Kalawellawa (Millakanda) (Kalu Ganga) | 5.27 | 🟡 Alert | -0.010 |  |
| 2026-12-04 08:13:15 | Panadugama (Nilwala Ganga) | 5.08 | 🟡 Alert | -0.027 |  |
| 2026-12-04 08:09:33 | Magura (Kalu Ganga) | 5.45 | 🟡 Alert | -0.039 |  |
| 2026-12-04 08:01:41 | Pitabeddara (Nilwala Ganga) | 1.40 | 🟢 Normal | 0.668 | 🔺 Rising |
| 2026-12-04 08:02:29 | Weraganthota (Mahaweli Ganga) | -1.65 | 🟢 Normal | 0.146 | 🔺 Rising |
| 2026-12-04 08:00:12 | Moraketiya (Walawe Ganga) | 1.75 | 🟢 Normal | 0.080 | 🔺 Rising |
| 2026-12-04 08:04:03 | Padiyathalawa (Maduru Oya) | 1.05 | 🟢 Normal | 0.052 | 🔺 Rising |
| 2026-12-04 08:01:32 | Thanamalwila (Kirindi Oya) | 1.42 | 🟢 Normal | 0.040 | 🔺 Rising |
| 2026-12-04 08:06:37 | Baddegama (Gin Ganga) | 3.05 | 🟢 Normal | 0.037 | 🔺 Rising |
| 2026-12-04 08:02:49 | Nagalagam Street (Kelani Ganga) | 0.58 | 🟢 Normal | 0.033 | 🔺 Rising |
| 2026-12-04 08:03:51 | Moragaswewa (Deduru Oya) | 1.73 | 🟢 Normal | 0.019 | 🔺 Rising |
| 2026-12-04 08:00:34 | Wellawaya (Kirindi Oya) | 1.41 | 🟢 Normal | 0.000 |  |
| 2026-12-04 08:02:46 | Nawalapitiya (Mahaweli Ganga) | 1.24 | 🟢 Normal | 0.000 |  |
| 2026-12-04 08:01:36 | Yaka Wewa (Ma Oya) | 1.10 | 🟢 Normal | 0.000 |  |
| 2026-12-04 08:04:28 | Horowpothana (Yan Oya) | 3.76 | 🟢 Normal | 0.000 |  |
| 2026-12-04 08:03:24 | Ellagawa (Kalu Ganga) | 5.74 | 🟢 Normal | 0.000 |  |
| 2026-12-04 08:02:49 | Putupaula (Kalu Ganga) | 1.38 | 🟢 Normal | 0.000 |  |
| 2026-12-04 08:04:58 | Holombuwa (Kelani Ganga) | 0.82 | 🟢 Normal | 0.000 |  |
| 2026-12-04 08:01:20 | Thanthirimale (Malwathu Oya) | 2.03 | 🟢 Normal | 0.000 |  |
| 2026-12-04 08:14:03 | Urawa (Nilwala Ganga) | 1.00 | 🟢 Normal | 0.000 |  |
| 2026-12-04 08:02:06 | Kuda Oya (Kirindi Oya) | 1.63 | 🟢 Normal | 0.000 |  |
| 2026-12-04 08:17:10 | Katharagama (Menik Ganga) | -0.03 | 🟢 Normal | -0.008 |  |
| 2026-12-04 08:05:18 | Galgamuwa (Mee Oya) | 0.62 | 🟢 Normal | -0.009 |  |
| 2026-12-04 08:06:35 | Deraniyagala (Kelani Ganga) | 0.67 | 🟢 Normal | -0.010 |  |
| 2026-12-04 08:00:39 | Thaldena (Mahaweli Ganga) | 0.66 | 🟢 Normal | -0.021 |  |
| 2026-12-04 08:02:57 | Norwood (Kelani Ganga) | 0.80 | 🟢 Normal | -0.030 |  |
| 2026-12-04 08:01:17 | Siyambalanduwa (Heda Oya) | 1.11 | 🟢 Normal | -0.041 |  |
| 2026-12-04 08:10:00 | Badalgama (Maha Oya) | 3.24 | 🟢 Normal | -0.049 |  |
| 2026-12-04 08:02:30 | Dunamale (Aththanagalu Oya) | 2.95 | 🟢 Normal | -0.049 |  |
| 2026-12-04 08:02:18 | Giriulla (Maha Oya) | 1.98 | 🟢 Normal | -0.049 |  |
| 2026-12-04 07:05:19 | Rathnapura (Kalu Ganga) | 2.08 | 🟢 Normal | -0.057 |  |
| 2026-12-04 08:01:26 | Nakkala (Kumbukkan Oya) | 1.49 | 🟢 Normal | -0.060 |  |
| 2026-12-04 08:04:20 | Manampitiya (Mahaweli Ganga) | 2.37 | 🟢 Normal | -0.060 |  |
| 2026-12-04 08:00:08 | Peradeniya (Mahaweli Ganga) | 2.30 | 🟢 Normal | -0.062 |  |
| 2026-12-04 08:03:49 | Hanwella (Kelani Ganga) | 2.77 | 🟢 Normal | -0.070 |  |
| 2026-12-04 08:08:13 | Glencourse (Kelani Ganga) | 10.54 | 🟢 Normal | -0.082 |  |
| 2026-12-04 07:04:25 | Thawalama (Gin Ganga) | 2.40 | 🟢 Normal | -0.151 |  |
| 2026-12-04 08:01:40 | Kithulgala (Kelani Ganga) | 1.72 | 🟢 Normal | -0.281 |  |

## River Water Level Charts by Station

### Thalgahagoda (Nilwala Ganga)

![Thalgahagoda](images/stations/thalgahagoda.png)

### Kalawellawa (Millakanda) (Kalu Ganga)

![Kalawellawa (Millakanda)](images/stations/kalawellawa-(millakanda).png)

### Panadugama (Nilwala Ganga)

![Panadugama](images/stations/panadugama.png)

### Magura (Kalu Ganga)

![Magura](images/stations/magura.png)

### Pitabeddara (Nilwala Ganga)

![Pitabeddara](images/stations/pitabeddara.png)

### Weraganthota (Mahaweli Ganga)

![Weraganthota](images/stations/weraganthota.png)

### Moraketiya (Walawe Ganga)

![Moraketiya](images/stations/moraketiya.png)

### Padiyathalawa (Maduru Oya)

![Padiyathalawa](images/stations/padiyathalawa.png)

### Thanamalwila (Kirindi Oya)

![Thanamalwila](images/stations/thanamalwila.png)

### Baddegama (Gin Ganga)

![Baddegama](images/stations/baddegama.png)

### Nagalagam Street (Kelani Ganga)

![Nagalagam Street](images/stations/nagalagam-street.png)

### Moragaswewa (Deduru Oya)

![Moragaswewa](images/stations/moragaswewa.png)

### Wellawaya (Kirindi Oya)

![Wellawaya](images/stations/wellawaya.png)

### Nawalapitiya (Mahaweli Ganga)

![Nawalapitiya](images/stations/nawalapitiya.png)

### Yaka Wewa (Ma Oya)

![Yaka Wewa](images/stations/yaka-wewa.png)

### Horowpothana (Yan Oya)

![Horowpothana](images/stations/horowpothana.png)

### Ellagawa (Kalu Ganga)

![Ellagawa](images/stations/ellagawa.png)

### Putupaula (Kalu Ganga)

![Putupaula](images/stations/putupaula.png)

### Holombuwa (Kelani Ganga)

![Holombuwa](images/stations/holombuwa.png)

### Thanthirimale (Malwathu Oya)

![Thanthirimale](images/stations/thanthirimale.png)

### Urawa (Nilwala Ganga)

![Urawa](images/stations/urawa.png)

### Kuda Oya (Kirindi Oya)

![Kuda Oya](images/stations/kuda-oya.png)

### Katharagama (Menik Ganga)

![Katharagama](images/stations/katharagama.png)

### Galgamuwa (Mee Oya)

![Galgamuwa](images/stations/galgamuwa.png)

### Deraniyagala (Kelani Ganga)

![Deraniyagala](images/stations/deraniyagala.png)

### Thaldena (Mahaweli Ganga)

![Thaldena](images/stations/thaldena.png)

### Norwood (Kelani Ganga)

![Norwood](images/stations/norwood.png)

### Siyambalanduwa (Heda Oya)

![Siyambalanduwa](images/stations/siyambalanduwa.png)

### Badalgama (Maha Oya)

![Badalgama](images/stations/badalgama.png)

### Dunamale (Aththanagalu Oya)

![Dunamale](images/stations/dunamale.png)

### Giriulla (Maha Oya)

![Giriulla](images/stations/giriulla.png)

### Rathnapura (Kalu Ganga)

![Rathnapura](images/stations/rathnapura.png)

### Nakkala (Kumbukkan Oya)

![Nakkala](images/stations/nakkala.png)

### Manampitiya (Mahaweli Ganga)

![Manampitiya](images/stations/manampitiya.png)

### Peradeniya (Mahaweli Ganga)

![Peradeniya](images/stations/peradeniya.png)

### Hanwella (Kelani Ganga)

![Hanwella](images/stations/hanwella.png)

### Glencourse (Kelani Ganga)

![Glencourse](images/stations/glencourse.png)

### Thawalama (Gin Ganga)

![Thawalama](images/stations/thawalama.png)

### Kithulgala (Kelani Ganga)

![Kithulgala](images/stations/kithulgala.png)

![Maintainer](https://img.shields.io/badge/maintainer-nuuuwan-red)
![MadeWith](https://img.shields.io/badge/made_with-python-blue)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)