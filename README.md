# lk_irrigation 🇱🇰

![Status: Live](https://img.shields.io/badge/status-live-brightgreen)
![LastUpdated](https://img.shields.io/badge/last_updated-2026--12--04_20:15:26-green)

Realtime Data about *River Water Levels* in Sri Lanka, from the [Irrigation Deptartment](https://www.irrigation.gov.lk)'s [Hydrology and Disaster Management](https://www.irrigation.gov.lk/web/index.php?option=com_content&view=article&id=27&Itemid=128&lang=en) Division.

- [Complete Dataset](data/rwlds) with **333,624 measurements** from **39** stations.
- [Scrape and load logic](src/lk_irrigation/rwld/RiverWaterLevelDataLoadMixin.py)
- [Original Data source](https://www.arcgis.com/apps/dashboards/2cffe83c9ff5497d97375498bdf3ff38)

🇱🇰 River water alerts: 🟡 Panadugama — Alert; 🟡 Kalawellawa (Millakanda) — Alert; 🟡 Thalgahagoda — Alert; 🟡 Magura — Alert
Source: Sri Lanka Irrigation Department https://www.irrigation.gov.lk
Repo: https://github.com/nuuuwan/lk_irrigation
## River Water Level Map

![River Water Level Map](images/map.png)

## Latest measurements

*There were **36** measurements in the last **1 hour**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-04 20:15:26 | Baddegama (Gin Ganga) | 2.98 | 🟢 Normal | 0.041 | 🔺 Rising |
| 2026-12-04 20:12:35 | Horowpothana (Yan Oya) | 3.68 | 🟢 Normal | -0.017 |  |
| 2026-12-04 20:11:04 | Panadugama (Nilwala Ganga) | 5.10 | 🟡 Alert | 0.089 | 🔺 Rising |
| 2026-12-04 20:11:04 | Ellagawa (Kalu Ganga) | 5.45 | 🟢 Normal | -0.035 |  |
| 2026-12-04 20:10:50 | Giriulla (Maha Oya) | 1.62 | 🟢 Normal | -0.019 |  |
| 2026-12-04 20:09:31 | Kalawellawa (Millakanda) (Kalu Ganga) | 5.08 | 🟡 Alert | 0.014 | 🔺 Rising |
| 2026-12-04 20:09:10 | Putupaula (Kalu Ganga) | 1.18 | 🟢 Normal | 0.000 |  |
| 2026-12-04 20:08:32 | Magura (Kalu Ganga) | 4.59 | 🟡 Alert | -0.050 |  |
| 2026-12-04 20:08:25 | Kithulgala (Kelani Ganga) | 1.84 | 🟢 Normal | -0.098 |  |
| 2026-12-04 20:07:27 | Thalgahagoda (Nilwala Ganga) | 1.53 | 🟡 Alert | 0.000 |  |
| 2026-12-04 20:07:22 | Norwood (Kelani Ganga) | 0.85 | 🟢 Normal | 0.000 |  |
| 2026-12-04 20:07:17 | Thanamalwila (Kirindi Oya) | 1.36 | 🟢 Normal | 0.000 |  |
| 2026-12-04 20:06:53 | Holombuwa (Kelani Ganga) | 0.77 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-04 20:06:43 | Rathnapura (Kalu Ganga) | 1.71 | 🟢 Normal | -0.019 |  |
| 2026-12-04 20:06:09 | Moraketiya (Walawe Ganga) | 1.70 | 🟢 Normal | 0.000 |  |
| 2026-12-04 20:05:12 | Hanwella (Kelani Ganga) | 2.08 | 🟢 Normal | -0.080 |  |
| 2026-12-04 20:05:02 | Manampitiya (Mahaweli Ganga) | 2.02 | 🟢 Normal | 0.090 | 🔺 Rising |
| 2026-12-04 20:05:01 | Urawa (Nilwala Ganga) | 0.95 | 🟢 Normal | 0.000 |  |
| 2026-12-04 20:04:40 | Nakkala (Kumbukkan Oya) | 1.38 | 🟢 Normal | 0.079 | 🔺 Rising |
| 2026-12-04 20:04:11 | Thaldena (Mahaweli Ganga) | 1.05 | 🟢 Normal | 0.109 | 🔺 Rising |
| 2026-12-04 20:04:10 | Siyambalanduwa (Heda Oya) | 0.95 | 🟢 Normal | 0.000 |  |
| 2026-12-04 20:04:05 | Nagalagam Street (Kelani Ganga) | 0.58 | 🟢 Normal | 0.126 | 🔺 Rising |
| 2026-12-04 20:03:56 | Deraniyagala (Kelani Ganga) | 0.59 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-04 20:03:50 | Katharagama (Menik Ganga) | -0.08 | 🟢 Normal | -0.010 |  |
| 2026-12-04 20:02:43 | Dunamale (Aththanagalu Oya) | 2.38 | 🟢 Normal | -0.043 |  |
| 2026-12-04 20:02:37 | Padiyathalawa (Maduru Oya) | 1.35 | 🟢 Normal | -0.032 |  |
| 2026-12-04 20:02:31 | Moragaswewa (Deduru Oya) | 2.35 | 🟢 Normal | 0.021 | 🔺 Rising |
| 2026-12-04 20:02:27 | Glencourse (Kelani Ganga) | 9.98 | 🟢 Normal | 0.011 | 🔺 Rising |
| 2026-12-04 20:02:18 | Thawalama (Gin Ganga) | 2.54 | 🟢 Normal | 0.150 | 🔺 Rising |
| 2026-12-04 20:02:10 | Kuda Oya (Kirindi Oya) | 1.60 | 🟢 Normal | 0.000 |  |
| 2026-12-04 20:02:06 | Peradeniya (Mahaweli Ganga) | 2.54 | 🟢 Normal | 0.069 | 🔺 Rising |
| 2026-12-04 20:02:06 | Badalgama (Maha Oya) | 2.92 | 🟢 Normal | -0.021 |  |
| 2026-12-04 20:01:41 | Yaka Wewa (Ma Oya) | 0.85 | 🟢 Normal | 0.000 |  |
| 2026-12-04 20:01:33 | Nawalapitiya (Mahaweli Ganga) | 1.16 | 🟢 Normal | -0.010 |  |
| 2026-12-04 20:00:58 | Pitabeddara (Nilwala Ganga) | 1.89 | 🟢 Normal | -0.061 |  |
| 2026-12-04 20:00:15 | Wellawaya (Kirindi Oya) | 1.12 | 🟢 Normal | -0.010 |  |

## Latest by Station

*⌛ = Latest measurement is older than **24 hours**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-04 20:11:04 | Panadugama (Nilwala Ganga) | 5.10 | 🟡 Alert | 0.089 | 🔺 Rising |
| 2026-12-04 20:09:31 | Kalawellawa (Millakanda) (Kalu Ganga) | 5.08 | 🟡 Alert | 0.014 | 🔺 Rising |
| 2026-12-04 20:07:27 | Thalgahagoda (Nilwala Ganga) | 1.53 | 🟡 Alert | 0.000 |  |
| 2026-12-04 20:08:32 | Magura (Kalu Ganga) | 4.59 | 🟡 Alert | -0.050 |  |
| 2026-12-04 20:02:18 | Thawalama (Gin Ganga) | 2.54 | 🟢 Normal | 0.150 | 🔺 Rising |
| 2026-12-04 20:04:05 | Nagalagam Street (Kelani Ganga) | 0.58 | 🟢 Normal | 0.126 | 🔺 Rising |
| 2026-12-04 20:04:11 | Thaldena (Mahaweli Ganga) | 1.05 | 🟢 Normal | 0.109 | 🔺 Rising |
| 2026-12-04 20:05:02 | Manampitiya (Mahaweli Ganga) | 2.02 | 🟢 Normal | 0.090 | 🔺 Rising |
| 2026-12-04 20:04:40 | Nakkala (Kumbukkan Oya) | 1.38 | 🟢 Normal | 0.079 | 🔺 Rising |
| 2026-12-04 18:02:27 | Weraganthota (Mahaweli Ganga) | -1.82 | 🟢 Normal | 0.078 | 🔺 Rising |
| 2026-12-04 20:02:06 | Peradeniya (Mahaweli Ganga) | 2.54 | 🟢 Normal | 0.069 | 🔺 Rising |
| 2026-12-04 20:15:26 | Baddegama (Gin Ganga) | 2.98 | 🟢 Normal | 0.041 | 🔺 Rising |
| 2026-12-04 20:02:31 | Moragaswewa (Deduru Oya) | 2.35 | 🟢 Normal | 0.021 | 🔺 Rising |
| 2026-12-04 20:02:27 | Glencourse (Kelani Ganga) | 9.98 | 🟢 Normal | 0.011 | 🔺 Rising |
| 2026-12-04 20:03:56 | Deraniyagala (Kelani Ganga) | 0.59 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-04 20:06:53 | Holombuwa (Kelani Ganga) | 0.77 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-04 20:01:41 | Yaka Wewa (Ma Oya) | 0.85 | 🟢 Normal | 0.000 |  |
| 2026-12-04 18:06:39 | Galgamuwa (Mee Oya) | 0.64 | 🟢 Normal | 0.000 |  |
| 2026-12-04 20:07:22 | Norwood (Kelani Ganga) | 0.85 | 🟢 Normal | 0.000 |  |
| 2026-12-04 20:06:09 | Moraketiya (Walawe Ganga) | 1.70 | 🟢 Normal | 0.000 |  |
| 2026-12-04 20:04:10 | Siyambalanduwa (Heda Oya) | 0.95 | 🟢 Normal | 0.000 |  |
| 2026-12-04 20:09:10 | Putupaula (Kalu Ganga) | 1.18 | 🟢 Normal | 0.000 |  |
| 2026-12-04 18:01:02 | Thanthirimale (Malwathu Oya) | 2.01 | 🟢 Normal | 0.000 |  |
| 2026-12-04 20:05:01 | Urawa (Nilwala Ganga) | 0.95 | 🟢 Normal | 0.000 |  |
| 2026-12-04 20:02:10 | Kuda Oya (Kirindi Oya) | 1.60 | 🟢 Normal | 0.000 |  |
| 2026-12-04 20:07:17 | Thanamalwila (Kirindi Oya) | 1.36 | 🟢 Normal | 0.000 |  |
| 2026-12-04 20:03:50 | Katharagama (Menik Ganga) | -0.08 | 🟢 Normal | -0.010 |  |
| 2026-12-04 20:01:33 | Nawalapitiya (Mahaweli Ganga) | 1.16 | 🟢 Normal | -0.010 |  |
| 2026-12-04 20:00:15 | Wellawaya (Kirindi Oya) | 1.12 | 🟢 Normal | -0.010 |  |
| 2026-12-04 20:12:35 | Horowpothana (Yan Oya) | 3.68 | 🟢 Normal | -0.017 |  |
| 2026-12-04 20:06:43 | Rathnapura (Kalu Ganga) | 1.71 | 🟢 Normal | -0.019 |  |
| 2026-12-04 20:10:50 | Giriulla (Maha Oya) | 1.62 | 🟢 Normal | -0.019 |  |
| 2026-12-04 20:02:06 | Badalgama (Maha Oya) | 2.92 | 🟢 Normal | -0.021 |  |
| 2026-12-04 20:02:37 | Padiyathalawa (Maduru Oya) | 1.35 | 🟢 Normal | -0.032 |  |
| 2026-12-04 20:11:04 | Ellagawa (Kalu Ganga) | 5.45 | 🟢 Normal | -0.035 |  |
| 2026-12-04 20:02:43 | Dunamale (Aththanagalu Oya) | 2.38 | 🟢 Normal | -0.043 |  |
| 2026-12-04 20:00:58 | Pitabeddara (Nilwala Ganga) | 1.89 | 🟢 Normal | -0.061 |  |
| 2026-12-04 20:05:12 | Hanwella (Kelani Ganga) | 2.08 | 🟢 Normal | -0.080 |  |
| 2026-12-04 20:08:25 | Kithulgala (Kelani Ganga) | 1.84 | 🟢 Normal | -0.098 |  |

## River Water Level Charts by Station

### Panadugama (Nilwala Ganga)

![Panadugama](images/stations/panadugama.png)

### Kalawellawa (Millakanda) (Kalu Ganga)

![Kalawellawa (Millakanda)](images/stations/kalawellawa-(millakanda).png)

### Thalgahagoda (Nilwala Ganga)

![Thalgahagoda](images/stations/thalgahagoda.png)

### Magura (Kalu Ganga)

![Magura](images/stations/magura.png)

### Thawalama (Gin Ganga)

![Thawalama](images/stations/thawalama.png)

### Nagalagam Street (Kelani Ganga)

![Nagalagam Street](images/stations/nagalagam-street.png)

### Thaldena (Mahaweli Ganga)

![Thaldena](images/stations/thaldena.png)

### Manampitiya (Mahaweli Ganga)

![Manampitiya](images/stations/manampitiya.png)

### Nakkala (Kumbukkan Oya)

![Nakkala](images/stations/nakkala.png)

### Weraganthota (Mahaweli Ganga)

![Weraganthota](images/stations/weraganthota.png)

### Peradeniya (Mahaweli Ganga)

![Peradeniya](images/stations/peradeniya.png)

### Baddegama (Gin Ganga)

![Baddegama](images/stations/baddegama.png)

### Moragaswewa (Deduru Oya)

![Moragaswewa](images/stations/moragaswewa.png)

### Glencourse (Kelani Ganga)

![Glencourse](images/stations/glencourse.png)

### Deraniyagala (Kelani Ganga)

![Deraniyagala](images/stations/deraniyagala.png)

### Holombuwa (Kelani Ganga)

![Holombuwa](images/stations/holombuwa.png)

### Yaka Wewa (Ma Oya)

![Yaka Wewa](images/stations/yaka-wewa.png)

### Galgamuwa (Mee Oya)

![Galgamuwa](images/stations/galgamuwa.png)

### Norwood (Kelani Ganga)

![Norwood](images/stations/norwood.png)

### Moraketiya (Walawe Ganga)

![Moraketiya](images/stations/moraketiya.png)

### Siyambalanduwa (Heda Oya)

![Siyambalanduwa](images/stations/siyambalanduwa.png)

### Putupaula (Kalu Ganga)

![Putupaula](images/stations/putupaula.png)

### Thanthirimale (Malwathu Oya)

![Thanthirimale](images/stations/thanthirimale.png)

### Urawa (Nilwala Ganga)

![Urawa](images/stations/urawa.png)

### Kuda Oya (Kirindi Oya)

![Kuda Oya](images/stations/kuda-oya.png)

### Thanamalwila (Kirindi Oya)

![Thanamalwila](images/stations/thanamalwila.png)

### Katharagama (Menik Ganga)

![Katharagama](images/stations/katharagama.png)

### Nawalapitiya (Mahaweli Ganga)

![Nawalapitiya](images/stations/nawalapitiya.png)

### Wellawaya (Kirindi Oya)

![Wellawaya](images/stations/wellawaya.png)

### Horowpothana (Yan Oya)

![Horowpothana](images/stations/horowpothana.png)

### Rathnapura (Kalu Ganga)

![Rathnapura](images/stations/rathnapura.png)

### Giriulla (Maha Oya)

![Giriulla](images/stations/giriulla.png)

### Badalgama (Maha Oya)

![Badalgama](images/stations/badalgama.png)

### Padiyathalawa (Maduru Oya)

![Padiyathalawa](images/stations/padiyathalawa.png)

### Ellagawa (Kalu Ganga)

![Ellagawa](images/stations/ellagawa.png)

### Dunamale (Aththanagalu Oya)

![Dunamale](images/stations/dunamale.png)

### Pitabeddara (Nilwala Ganga)

![Pitabeddara](images/stations/pitabeddara.png)

### Hanwella (Kelani Ganga)

![Hanwella](images/stations/hanwella.png)

### Kithulgala (Kelani Ganga)

![Kithulgala](images/stations/kithulgala.png)

![Maintainer](https://img.shields.io/badge/maintainer-nuuuwan-red)
![MadeWith](https://img.shields.io/badge/made_with-python-blue)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)