# lk_irrigation 🇱🇰

![Status: Live](https://img.shields.io/badge/status-live-brightgreen)
![LastUpdated](https://img.shields.io/badge/last_updated-2026--12--04_06:39:28-green)

Realtime Data about *River Water Levels* in Sri Lanka, from the [Irrigation Deptartment](https://www.irrigation.gov.lk)'s [Hydrology and Disaster Management](https://www.irrigation.gov.lk/web/index.php?option=com_content&view=article&id=27&Itemid=128&lang=en) Division.

- [Complete Dataset](data/rwlds) with **333,087 measurements** from **39** stations.
- [Scrape and load logic](src/lk_irrigation/rwld/RiverWaterLevelDataLoadMixin.py)
- [Original Data source](https://www.arcgis.com/apps/dashboards/2cffe83c9ff5497d97375498bdf3ff38)

🇱🇰 River water alerts: 🟡 Kalawellawa (Millakanda) — Alert; 🟡 Thalgahagoda — Alert; 🟡 Magura — Alert; 🟡 Panadugama — Alert
Source: Sri Lanka Irrigation Department https://www.irrigation.gov.lk
Repo: https://github.com/nuuuwan/lk_irrigation
## River Water Level Map

![River Water Level Map](images/map.png)

## Latest measurements

*There were **3** measurements in the last **1 hour**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-04 06:39:28 | Galgamuwa (Mee Oya) | 0.63 | 🟢 Normal | 0.019 | 🔺 Rising |
| 2026-12-04 06:13:26 | Baddegama (Gin Ganga) | 3.01 | 🟢 Normal | 0.000 |  |
| 2026-12-04 06:13:09 | Baddegama (Gin Ganga) | 3.01 | 🟢 Normal | 0.000 |  |

## Latest by Station

*⌛ = Latest measurement is older than **24 hours**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-04 06:03:20 | Kalawellawa (Millakanda) (Kalu Ganga) | 5.22 | 🟡 Alert | 0.248 | 🔺 Rising |
| 2026-12-04 06:01:07 | Thalgahagoda (Nilwala Ganga) | 1.53 | 🟡 Alert | 0.010 | 🔺 Rising |
| 2026-12-04 06:03:45 | Magura (Kalu Ganga) | 5.50 | 🟡 Alert | 0.000 |  |
| 2026-12-04 06:04:20 | Panadugama (Nilwala Ganga) | 5.12 | 🟡 Alert | -0.028 |  |
| 2026-12-04 06:03:00 | Kithulgala (Kelani Ganga) | 1.79 | 🟢 Normal | 0.103 | 🔺 Rising |
| 2026-12-04 06:03:33 | Thanamalwila (Kirindi Oya) | 1.35 | 🟢 Normal | 0.052 | 🔺 Rising |
| 2026-12-04 06:01:48 | Putupaula (Kalu Ganga) | 1.49 | 🟢 Normal | 0.034 | 🔺 Rising |
| 2026-12-04 06:05:47 | Badalgama (Maha Oya) | 3.31 | 🟢 Normal | 0.020 | 🔺 Rising |
| 2026-12-04 06:39:28 | Galgamuwa (Mee Oya) | 0.63 | 🟢 Normal | 0.019 | 🔺 Rising |
| 2026-12-04 06:02:20 | Moragaswewa (Deduru Oya) | 1.68 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-04 06:01:46 | Yaka Wewa (Ma Oya) | 1.10 | 🟢 Normal | 0.000 |  |
| 2026-12-04 06:04:50 | Norwood (Kelani Ganga) | 0.83 | 🟢 Normal | 0.000 |  |
| 2026-12-04 06:13:26 | Baddegama (Gin Ganga) | 3.01 | 🟢 Normal | 0.000 |  |
| 2026-12-04 06:04:21 | Nagalagam Street (Kelani Ganga) | 0.52 | 🟢 Normal | 0.000 |  |
| 2026-12-04 06:01:19 | Kuda Oya (Kirindi Oya) | 1.63 | 🟢 Normal | 0.000 |  |
| 2026-12-04 06:07:52 | Urawa (Nilwala Ganga) | 1.01 | 🟢 Normal | -0.005 |  |
| 2026-12-04 06:07:20 | Weraganthota (Mahaweli Ganga) | -1.64 | 🟢 Normal | -0.005 |  |
| 2026-12-04 06:06:43 | Ellagawa (Kalu Ganga) | 5.75 | 🟢 Normal | -0.009 |  |
| 2026-12-04 06:03:12 | Nawalapitiya (Mahaweli Ganga) | 1.23 | 🟢 Normal | -0.010 |  |
| 2026-12-04 06:02:57 | Giriulla (Maha Oya) | 2.08 | 🟢 Normal | -0.010 |  |
| 2026-12-04 06:03:10 | Katharagama (Menik Ganga) | 0.00 | 🟢 Normal | -0.012 |  |
| 2026-12-04 06:06:10 | Holombuwa (Kelani Ganga) | 0.88 | 🟢 Normal | -0.020 |  |
| 2026-12-04 06:05:14 | Peradeniya (Mahaweli Ganga) | 2.38 | 🟢 Normal | -0.029 |  |
| 2026-12-04 06:04:01 | Wellawaya (Kirindi Oya) | 1.42 | 🟢 Normal | -0.030 |  |
| 2026-12-04 06:07:01 | Horowpothana (Yan Oya) | 3.77 | 🟢 Normal | -0.039 |  |
| 2026-12-04 06:04:23 | Siyambalanduwa (Heda Oya) | 1.27 | 🟢 Normal | -0.040 |  |
| 2026-12-04 06:02:23 | Rathnapura (Kalu Ganga) | 2.14 | 🟢 Normal | -0.045 |  |
| 2026-12-04 06:07:25 | Dunamale (Aththanagalu Oya) | 3.05 | 🟢 Normal | -0.047 |  |
| 2026-12-04 06:08:29 | Hanwella (Kelani Ganga) | 2.90 | 🟢 Normal | -0.049 |  |
| 2026-12-04 06:04:38 | Manampitiya (Mahaweli Ganga) | 2.49 | 🟢 Normal | -0.069 |  |
| 2026-12-04 06:02:57 | Nakkala (Kumbukkan Oya) | 1.59 | 🟢 Normal | -0.070 |  |
| 2026-12-04 05:03:08 | Pitabeddara (Nilwala Ganga) | 1.48 | 🟢 Normal | -0.081 |  |
| 2026-12-04 06:03:02 | Glencourse (Kelani Ganga) | 10.60 | 🟢 Normal | -0.088 |  |
| 2026-12-04 06:03:26 | Moraketiya (Walawe Ganga) | 1.50 | 🟢 Normal | -0.095 |  |
| 2026-12-04 06:00:27 | Padiyathalawa (Maduru Oya) | 1.00 | 🟢 Normal | -0.113 |  |
| 2026-12-03 18:03:03 | Thanthirimale (Malwathu Oya) | 2.32 | 🟢 Normal | -0.142 |  |
| 2026-12-04 06:04:41 | Deraniyagala (Kelani Ganga) | 0.71 | 🟢 Normal | -0.144 |  |
| 2026-12-04 06:00:45 | Thawalama (Gin Ganga) | 2.56 | 🟢 Normal | -0.169 |  |
| 2026-12-04 06:05:58 | Thaldena (Mahaweli Ganga) | 0.68 | 🟢 Normal | -72.000 |  |

## River Water Level Charts by Station

### Kalawellawa (Millakanda) (Kalu Ganga)

![Kalawellawa (Millakanda)](images/stations/kalawellawa-(millakanda).png)

### Thalgahagoda (Nilwala Ganga)

![Thalgahagoda](images/stations/thalgahagoda.png)

### Magura (Kalu Ganga)

![Magura](images/stations/magura.png)

### Panadugama (Nilwala Ganga)

![Panadugama](images/stations/panadugama.png)

### Kithulgala (Kelani Ganga)

![Kithulgala](images/stations/kithulgala.png)

### Thanamalwila (Kirindi Oya)

![Thanamalwila](images/stations/thanamalwila.png)

### Putupaula (Kalu Ganga)

![Putupaula](images/stations/putupaula.png)

### Badalgama (Maha Oya)

![Badalgama](images/stations/badalgama.png)

### Galgamuwa (Mee Oya)

![Galgamuwa](images/stations/galgamuwa.png)

### Moragaswewa (Deduru Oya)

![Moragaswewa](images/stations/moragaswewa.png)

### Yaka Wewa (Ma Oya)

![Yaka Wewa](images/stations/yaka-wewa.png)

### Norwood (Kelani Ganga)

![Norwood](images/stations/norwood.png)

### Baddegama (Gin Ganga)

![Baddegama](images/stations/baddegama.png)

### Nagalagam Street (Kelani Ganga)

![Nagalagam Street](images/stations/nagalagam-street.png)

### Kuda Oya (Kirindi Oya)

![Kuda Oya](images/stations/kuda-oya.png)

### Urawa (Nilwala Ganga)

![Urawa](images/stations/urawa.png)

### Weraganthota (Mahaweli Ganga)

![Weraganthota](images/stations/weraganthota.png)

### Ellagawa (Kalu Ganga)

![Ellagawa](images/stations/ellagawa.png)

### Nawalapitiya (Mahaweli Ganga)

![Nawalapitiya](images/stations/nawalapitiya.png)

### Giriulla (Maha Oya)

![Giriulla](images/stations/giriulla.png)

### Katharagama (Menik Ganga)

![Katharagama](images/stations/katharagama.png)

### Holombuwa (Kelani Ganga)

![Holombuwa](images/stations/holombuwa.png)

### Peradeniya (Mahaweli Ganga)

![Peradeniya](images/stations/peradeniya.png)

### Wellawaya (Kirindi Oya)

![Wellawaya](images/stations/wellawaya.png)

### Horowpothana (Yan Oya)

![Horowpothana](images/stations/horowpothana.png)

### Siyambalanduwa (Heda Oya)

![Siyambalanduwa](images/stations/siyambalanduwa.png)

### Rathnapura (Kalu Ganga)

![Rathnapura](images/stations/rathnapura.png)

### Dunamale (Aththanagalu Oya)

![Dunamale](images/stations/dunamale.png)

### Hanwella (Kelani Ganga)

![Hanwella](images/stations/hanwella.png)

### Manampitiya (Mahaweli Ganga)

![Manampitiya](images/stations/manampitiya.png)

### Nakkala (Kumbukkan Oya)

![Nakkala](images/stations/nakkala.png)

### Pitabeddara (Nilwala Ganga)

![Pitabeddara](images/stations/pitabeddara.png)

### Glencourse (Kelani Ganga)

![Glencourse](images/stations/glencourse.png)

### Moraketiya (Walawe Ganga)

![Moraketiya](images/stations/moraketiya.png)

### Padiyathalawa (Maduru Oya)

![Padiyathalawa](images/stations/padiyathalawa.png)

### Thanthirimale (Malwathu Oya)

![Thanthirimale](images/stations/thanthirimale.png)

### Deraniyagala (Kelani Ganga)

![Deraniyagala](images/stations/deraniyagala.png)

### Thawalama (Gin Ganga)

![Thawalama](images/stations/thawalama.png)

### Thaldena (Mahaweli Ganga)

![Thaldena](images/stations/thaldena.png)

![Maintainer](https://img.shields.io/badge/maintainer-nuuuwan-red)
![MadeWith](https://img.shields.io/badge/made_with-python-blue)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)