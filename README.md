# lk_irrigation 🇱🇰

![Status: Live](https://img.shields.io/badge/status-live-brightgreen)
![LastUpdated](https://img.shields.io/badge/last_updated-2026--12--13_18:07:34-green)

Realtime Data about *River Water Levels* in Sri Lanka, from the [Irrigation Deptartment](https://www.irrigation.gov.lk)'s [Hydrology and Disaster Management](https://www.irrigation.gov.lk/web/index.php?option=com_content&view=article&id=27&Itemid=128&lang=en) Division.

- [Complete Dataset](data/rwlds) with **341,619 measurements** from **39** stations.
- [Scrape and load logic](src/lk_irrigation/rwld/RiverWaterLevelDataLoadMixin.py)
- [Original Data source](https://www.arcgis.com/apps/dashboards/2cffe83c9ff5497d97375498bdf3ff38)

🇱🇰 River water alerts: 🟠 Manampitiya — Minor Flood
Source: Sri Lanka Irrigation Department https://www.irrigation.gov.lk
Repo: https://github.com/nuuuwan/lk_irrigation
## River Water Level Map

![River Water Level Map](images/map.png)

## Latest measurements

*There were **35** measurements in the last **1 hour**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-13 18:07:34 | Holombuwa (Kelani Ganga) | 0.80 | 🟢 Normal | 0.071 | 🔺 Rising |
| 2026-12-13 18:07:16 | Badalgama (Maha Oya) | 3.02 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-13 18:07:10 | Baddegama (Gin Ganga) | 1.31 | 🟢 Normal | -0.010 |  |
| 2026-12-13 18:06:35 | Glencourse (Kelani Ganga) | 9.72 | 🟢 Normal | -0.056 |  |
| 2026-12-13 18:06:12 | Kithulgala (Kelani Ganga) | 1.67 | 🟢 Normal | -0.143 |  |
| 2026-12-13 18:06:01 | Katharagama (Menik Ganga) | -0.05 | 🟢 Normal | 0.000 |  |
| 2026-12-13 18:06:01 | Nawalapitiya (Mahaweli Ganga) | 1.71 | 🟢 Normal | 0.299 | 🔺 Rising |
| 2026-12-13 18:05:51 | Urawa (Nilwala Ganga) | 0.76 | 🟢 Normal | 0.021 | 🔺 Rising |
| 2026-12-13 18:05:14 | Horowpothana (Yan Oya) | 2.35 | 🟢 Normal | 0.028 | 🔺 Rising |
| 2026-12-13 18:04:22 | Panadugama (Nilwala Ganga) | 3.38 | 🟢 Normal | -0.021 |  |
| 2026-12-13 18:04:09 | Galgamuwa (Mee Oya) | 1.12 | 🟢 Normal | 0.040 | 🔺 Rising |
| 2026-12-13 18:04:03 | Weraganthota (Mahaweli Ganga) | -0.45 | 🟢 Normal | 0.029 | 🔺 Rising |
| 2026-12-13 18:03:56 | Manampitiya (Mahaweli Ganga) | 4.35 | 🟠 Minor Flood | -0.210 |  |
| 2026-12-13 18:03:53 | Thawalama (Gin Ganga) | 1.82 | 🟢 Normal | 0.222 | 🔺 Rising |
| 2026-12-13 18:03:42 | Moragaswewa (Deduru Oya) | 3.88 | 🟢 Normal | 0.039 | 🔺 Rising |
| 2026-12-13 18:03:36 | Moraketiya (Walawe Ganga) | 1.08 | 🟢 Normal | -0.010 |  |
| 2026-12-13 18:03:25 | Hanwella (Kelani Ganga) | 1.89 | 🟢 Normal | -0.059 |  |
| 2026-12-13 18:03:11 | Deraniyagala (Kelani Ganga) | 0.70 | 🟢 Normal | -0.033 |  |
| 2026-12-13 18:03:03 | Giriulla (Maha Oya) | 1.75 | 🟢 Normal | 0.000 |  |
| 2026-12-13 18:02:59 | Pitabeddara (Nilwala Ganga) | 1.03 | 🟢 Normal | 0.000 |  |
| 2026-12-13 18:02:39 | Norwood (Kelani Ganga) | 0.90 | 🟢 Normal | 0.000 |  |
| 2026-12-13 18:02:34 | Ellagawa (Kalu Ganga) | 5.54 | 🟢 Normal | -0.061 |  |
| 2026-12-13 18:02:28 | Thanthirimale (Malwathu Oya) | 2.60 | 🟢 Normal | -0.040 |  |
| 2026-12-13 18:02:26 | Siyambalanduwa (Heda Oya) | 1.22 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-13 18:02:22 | Kalawellawa (Millakanda) (Kalu Ganga) | 2.60 | 🟢 Normal | 0.097 | 🔺 Rising |
| 2026-12-13 18:02:20 | Yaka Wewa (Ma Oya) | 0.58 | 🟢 Normal | 0.000 |  |
| 2026-12-13 18:02:12 | Kuda Oya (Kirindi Oya) | 1.54 | 🟢 Normal | 0.000 |  |
| 2026-12-13 18:02:00 | Magura (Kalu Ganga) | 2.71 | 🟢 Normal | 0.952 | 🔺 Rising |
| 2026-12-13 18:01:48 | Thanamalwila (Kirindi Oya) | 1.00 | 🟢 Normal | -0.030 |  |
| 2026-12-13 18:01:41 | Peradeniya (Mahaweli Ganga) | 3.33 | 🟢 Normal | 0.103 | 🔺 Rising |
| 2026-12-13 18:01:22 | Thaldena (Mahaweli Ganga) | 1.02 | 🟢 Normal | 0.000 |  |
| 2026-12-13 18:00:40 | Rathnapura (Kalu Ganga) | 1.84 | 🟢 Normal | 0.181 | 🔺 Rising |
| 2026-12-13 18:00:37 | Nagalagam Street (Kelani Ganga) | 0.55 | 🟢 Normal | -0.017 |  |
| 2026-12-13 18:00:33 | Putupaula (Kalu Ganga) | 0.78 | 🟢 Normal | -0.021 |  |
| 2026-12-13 18:00:17 | Wellawaya (Kirindi Oya) | 0.88 | 🟢 Normal | 0.031 | 🔺 Rising |

## Latest by Station

*⌛ = Latest measurement is older than **24 hours**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-13 18:03:56 | Manampitiya (Mahaweli Ganga) | 4.35 | 🟠 Minor Flood | -0.210 |  |
| 2026-12-13 18:02:00 | Magura (Kalu Ganga) | 2.71 | 🟢 Normal | 0.952 | 🔺 Rising |
| 2026-12-13 18:06:01 | Nawalapitiya (Mahaweli Ganga) | 1.71 | 🟢 Normal | 0.299 | 🔺 Rising |
| 2026-12-13 18:03:53 | Thawalama (Gin Ganga) | 1.82 | 🟢 Normal | 0.222 | 🔺 Rising |
| 2026-12-13 18:00:40 | Rathnapura (Kalu Ganga) | 1.84 | 🟢 Normal | 0.181 | 🔺 Rising |
| 2026-12-13 18:01:41 | Peradeniya (Mahaweli Ganga) | 3.33 | 🟢 Normal | 0.103 | 🔺 Rising |
| 2026-12-13 18:02:22 | Kalawellawa (Millakanda) (Kalu Ganga) | 2.60 | 🟢 Normal | 0.097 | 🔺 Rising |
| 2026-12-13 18:07:34 | Holombuwa (Kelani Ganga) | 0.80 | 🟢 Normal | 0.071 | 🔺 Rising |
| 2026-12-13 18:04:09 | Galgamuwa (Mee Oya) | 1.12 | 🟢 Normal | 0.040 | 🔺 Rising |
| 2026-12-13 18:03:42 | Moragaswewa (Deduru Oya) | 3.88 | 🟢 Normal | 0.039 | 🔺 Rising |
| 2026-12-13 17:04:51 | Thalgahagoda (Nilwala Ganga) | 0.72 | 🟢 Normal | 0.031 | 🔺 Rising |
| 2026-12-13 18:00:17 | Wellawaya (Kirindi Oya) | 0.88 | 🟢 Normal | 0.031 | 🔺 Rising |
| 2026-12-13 18:04:03 | Weraganthota (Mahaweli Ganga) | -0.45 | 🟢 Normal | 0.029 | 🔺 Rising |
| 2026-12-13 18:05:14 | Horowpothana (Yan Oya) | 2.35 | 🟢 Normal | 0.028 | 🔺 Rising |
| 2026-12-13 18:05:51 | Urawa (Nilwala Ganga) | 0.76 | 🟢 Normal | 0.021 | 🔺 Rising |
| 2026-12-13 18:02:26 | Siyambalanduwa (Heda Oya) | 1.22 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-13 18:07:16 | Badalgama (Maha Oya) | 3.02 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-13 18:02:20 | Yaka Wewa (Ma Oya) | 0.58 | 🟢 Normal | 0.000 |  |
| 2026-12-13 18:03:03 | Giriulla (Maha Oya) | 1.75 | 🟢 Normal | 0.000 |  |
| 2026-12-13 18:02:59 | Pitabeddara (Nilwala Ganga) | 1.03 | 🟢 Normal | 0.000 |  |
| 2026-12-13 18:02:39 | Norwood (Kelani Ganga) | 0.90 | 🟢 Normal | 0.000 |  |
| 2026-12-13 17:06:44 | Dunamale (Aththanagalu Oya) | 1.34 | 🟢 Normal | 0.000 |  |
| 2026-12-13 18:01:22 | Thaldena (Mahaweli Ganga) | 1.02 | 🟢 Normal | 0.000 |  |
| 2026-12-13 18:06:01 | Katharagama (Menik Ganga) | -0.05 | 🟢 Normal | 0.000 |  |
| 2026-12-13 18:02:12 | Kuda Oya (Kirindi Oya) | 1.54 | 🟢 Normal | 0.000 |  |
| 2026-12-13 18:07:10 | Baddegama (Gin Ganga) | 1.31 | 🟢 Normal | -0.010 |  |
| 2026-12-13 18:03:36 | Moraketiya (Walawe Ganga) | 1.08 | 🟢 Normal | -0.010 |  |
| 2026-12-13 18:00:37 | Nagalagam Street (Kelani Ganga) | 0.55 | 🟢 Normal | -0.017 |  |
| 2026-12-13 18:00:33 | Putupaula (Kalu Ganga) | 0.78 | 🟢 Normal | -0.021 |  |
| 2026-12-13 18:04:22 | Panadugama (Nilwala Ganga) | 3.38 | 🟢 Normal | -0.021 |  |
| 2026-12-13 17:01:23 | Nakkala (Kumbukkan Oya) | 1.60 | 🟢 Normal | -0.021 |  |
| 2026-12-13 18:01:48 | Thanamalwila (Kirindi Oya) | 1.00 | 🟢 Normal | -0.030 |  |
| 2026-12-13 18:03:11 | Deraniyagala (Kelani Ganga) | 0.70 | 🟢 Normal | -0.033 |  |
| 2026-12-13 18:02:28 | Thanthirimale (Malwathu Oya) | 2.60 | 🟢 Normal | -0.040 |  |
| 2026-12-13 17:15:47 | Padiyathalawa (Maduru Oya) | 1.20 | 🟢 Normal | -0.041 |  |
| 2026-12-13 18:06:35 | Glencourse (Kelani Ganga) | 9.72 | 🟢 Normal | -0.056 |  |
| 2026-12-13 18:03:25 | Hanwella (Kelani Ganga) | 1.89 | 🟢 Normal | -0.059 |  |
| 2026-12-13 18:02:34 | Ellagawa (Kalu Ganga) | 5.54 | 🟢 Normal | -0.061 |  |
| 2026-12-13 18:06:12 | Kithulgala (Kelani Ganga) | 1.67 | 🟢 Normal | -0.143 |  |

## River Water Level Charts by Station

### Manampitiya (Mahaweli Ganga)

![Manampitiya](images/stations/manampitiya.png)

### Magura (Kalu Ganga)

![Magura](images/stations/magura.png)

### Nawalapitiya (Mahaweli Ganga)

![Nawalapitiya](images/stations/nawalapitiya.png)

### Thawalama (Gin Ganga)

![Thawalama](images/stations/thawalama.png)

### Rathnapura (Kalu Ganga)

![Rathnapura](images/stations/rathnapura.png)

### Peradeniya (Mahaweli Ganga)

![Peradeniya](images/stations/peradeniya.png)

### Kalawellawa (Millakanda) (Kalu Ganga)

![Kalawellawa (Millakanda)](images/stations/kalawellawa-(millakanda).png)

### Holombuwa (Kelani Ganga)

![Holombuwa](images/stations/holombuwa.png)

### Galgamuwa (Mee Oya)

![Galgamuwa](images/stations/galgamuwa.png)

### Moragaswewa (Deduru Oya)

![Moragaswewa](images/stations/moragaswewa.png)

### Thalgahagoda (Nilwala Ganga)

![Thalgahagoda](images/stations/thalgahagoda.png)

### Wellawaya (Kirindi Oya)

![Wellawaya](images/stations/wellawaya.png)

### Weraganthota (Mahaweli Ganga)

![Weraganthota](images/stations/weraganthota.png)

### Horowpothana (Yan Oya)

![Horowpothana](images/stations/horowpothana.png)

### Urawa (Nilwala Ganga)

![Urawa](images/stations/urawa.png)

### Siyambalanduwa (Heda Oya)

![Siyambalanduwa](images/stations/siyambalanduwa.png)

### Badalgama (Maha Oya)

![Badalgama](images/stations/badalgama.png)

### Yaka Wewa (Ma Oya)

![Yaka Wewa](images/stations/yaka-wewa.png)

### Giriulla (Maha Oya)

![Giriulla](images/stations/giriulla.png)

### Pitabeddara (Nilwala Ganga)

![Pitabeddara](images/stations/pitabeddara.png)

### Norwood (Kelani Ganga)

![Norwood](images/stations/norwood.png)

### Dunamale (Aththanagalu Oya)

![Dunamale](images/stations/dunamale.png)

### Thaldena (Mahaweli Ganga)

![Thaldena](images/stations/thaldena.png)

### Katharagama (Menik Ganga)

![Katharagama](images/stations/katharagama.png)

### Kuda Oya (Kirindi Oya)

![Kuda Oya](images/stations/kuda-oya.png)

### Baddegama (Gin Ganga)

![Baddegama](images/stations/baddegama.png)

### Moraketiya (Walawe Ganga)

![Moraketiya](images/stations/moraketiya.png)

### Nagalagam Street (Kelani Ganga)

![Nagalagam Street](images/stations/nagalagam-street.png)

### Putupaula (Kalu Ganga)

![Putupaula](images/stations/putupaula.png)

### Panadugama (Nilwala Ganga)

![Panadugama](images/stations/panadugama.png)

### Nakkala (Kumbukkan Oya)

![Nakkala](images/stations/nakkala.png)

### Thanamalwila (Kirindi Oya)

![Thanamalwila](images/stations/thanamalwila.png)

### Deraniyagala (Kelani Ganga)

![Deraniyagala](images/stations/deraniyagala.png)

### Thanthirimale (Malwathu Oya)

![Thanthirimale](images/stations/thanthirimale.png)

### Padiyathalawa (Maduru Oya)

![Padiyathalawa](images/stations/padiyathalawa.png)

### Glencourse (Kelani Ganga)

![Glencourse](images/stations/glencourse.png)

### Hanwella (Kelani Ganga)

![Hanwella](images/stations/hanwella.png)

### Ellagawa (Kalu Ganga)

![Ellagawa](images/stations/ellagawa.png)

### Kithulgala (Kelani Ganga)

![Kithulgala](images/stations/kithulgala.png)

![Maintainer](https://img.shields.io/badge/maintainer-nuuuwan-red)
![MadeWith](https://img.shields.io/badge/made_with-python-blue)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)