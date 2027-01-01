# lk_irrigation 🇱🇰

![Status: Live](https://img.shields.io/badge/status-live-brightgreen)
![LastUpdated](https://img.shields.io/badge/last_updated-2027--01--01_08:03:49-green)

Realtime Data about *River Water Levels* in Sri Lanka, from the [Irrigation Deptartment](https://www.irrigation.gov.lk)'s [Hydrology and Disaster Management](https://www.irrigation.gov.lk/web/index.php?option=com_content&view=article&id=27&Itemid=128&lang=en) Division.

- [Complete Dataset](data/rwlds) with **358,246 measurements** from **39** stations.
- [Scrape and load logic](src/lk_irrigation/rwld/RiverWaterLevelDataLoadMixin.py)
- [Original Data source](https://www.arcgis.com/apps/dashboards/2cffe83c9ff5497d97375498bdf3ff38)

🇱🇰 River water alerts: No active alerts.
Source: Sri Lanka Irrigation Department https://www.irrigation.gov.lk
Repo: https://github.com/nuuuwan/lk_irrigation
## River Water Level Map

![River Water Level Map](images/map.png)

## Latest measurements

*There were **22** measurements in the last **1 hour**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2027-01-01 08:03:49 | Manampitiya (Mahaweli Ganga) | 2.50 | 🟢 Normal | 0.000 |  |
| 2027-01-01 08:03:49 | Ellagawa (Kalu Ganga) | 4.71 | 🟢 Normal | 0.030 | 🔺 Rising |
| 2027-01-01 08:03:48 | Norwood (Kelani Ganga) | 0.70 | 🟢 Normal | 0.000 |  |
| 2027-01-01 08:03:18 | Baddegama (Gin Ganga) | 1.84 | 🟢 Normal | 0.032 | 🔺 Rising |
| 2027-01-01 08:03:16 | Nawalapitiya (Mahaweli Ganga) | 0.95 | 🟢 Normal | 0.000 |  |
| 2027-01-01 08:03:15 | Deraniyagala (Kelani Ganga) | 0.43 | 🟢 Normal | 0.000 |  |
| 2027-01-01 08:03:13 | Weraganthota (Mahaweli Ganga) | -0.22 | 🟢 Normal | 0.105 | 🔺 Rising |
| 2027-01-01 08:03:07 | Katharagama (Menik Ganga) | 0.33 | 🟢 Normal | 0.000 |  |
| 2027-01-01 08:03:04 | Giriulla (Maha Oya) | 1.10 | 🟢 Normal | 0.000 |  |
| 2027-01-01 08:02:56 | Hanwella (Kelani Ganga) | 0.91 | 🟢 Normal | -0.010 |  |
| 2027-01-01 08:02:54 | Glencourse (Kelani Ganga) | 9.19 | 🟢 Normal | -0.059 |  |
| 2027-01-01 08:02:45 | Magura (Kalu Ganga) | 1.50 | 🟢 Normal | -0.011 |  |
| 2027-01-01 08:02:44 | Wellawaya (Kirindi Oya) | 1.39 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2027-01-01 08:02:39 | Kalawellawa (Millakanda) (Kalu Ganga) | 2.35 | 🟢 Normal | -0.071 |  |
| 2027-01-01 08:02:38 | Moraketiya (Walawe Ganga) | 1.80 | 🟢 Normal | 0.000 |  |
| 2027-01-01 08:02:20 | Horowpothana (Yan Oya) | 2.41 | 🟢 Normal | 0.031 | 🔺 Rising |
| 2027-01-01 08:02:10 | Kuda Oya (Kirindi Oya) | 1.50 | 🟢 Normal | 0.000 |  |
| 2027-01-01 08:00:57 | Nagalagam Street (Kelani Ganga) | 0.41 | 🟢 Normal | 0.016 | 🔺 Rising |
| 2027-01-01 08:00:43 | Nakkala (Kumbukkan Oya) | 1.70 | 🟢 Normal | 0.061 | 🔺 Rising |
| 2027-01-01 08:00:36 | Thanthirimale (Malwathu Oya) | 1.25 | 🟢 Normal | 0.000 |  |
| 2027-01-01 07:43:13 | Pitabeddara (Nilwala Ganga) | 0.89 | 🟢 Normal | -0.056 |  |
| 2027-01-01 07:20:32 | Urawa (Nilwala Ganga) | 0.58 | 🟢 Normal | 0.000 |  |

## Latest by Station

*⌛ = Latest measurement is older than **24 hours**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2027-01-01 07:02:04 | Kithulgala (Kelani Ganga) | 1.80 | 🟢 Normal | 0.413 | 🔺 Rising |
| 2027-01-01 08:03:13 | Weraganthota (Mahaweli Ganga) | -0.22 | 🟢 Normal | 0.105 | 🔺 Rising |
| 2027-01-01 08:00:43 | Nakkala (Kumbukkan Oya) | 1.70 | 🟢 Normal | 0.061 | 🔺 Rising |
| 2027-01-01 08:03:18 | Baddegama (Gin Ganga) | 1.84 | 🟢 Normal | 0.032 | 🔺 Rising |
| 2027-01-01 08:02:20 | Horowpothana (Yan Oya) | 2.41 | 🟢 Normal | 0.031 | 🔺 Rising |
| 2027-01-01 08:03:49 | Ellagawa (Kalu Ganga) | 4.71 | 🟢 Normal | 0.030 | 🔺 Rising |
| 2027-01-01 08:00:57 | Nagalagam Street (Kelani Ganga) | 0.41 | 🟢 Normal | 0.016 | 🔺 Rising |
| 2027-01-01 08:02:44 | Wellawaya (Kirindi Oya) | 1.39 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2027-01-01 08:03:16 | Nawalapitiya (Mahaweli Ganga) | 0.95 | 🟢 Normal | 0.000 |  |
| 2027-01-01 07:01:42 | Yaka Wewa (Ma Oya) | 0.59 | 🟢 Normal | 0.000 |  |
| 2027-01-01 08:03:04 | Giriulla (Maha Oya) | 1.10 | 🟢 Normal | 0.000 |  |
| 2027-01-01 07:07:51 | Galgamuwa (Mee Oya) | 0.35 | 🟢 Normal | 0.000 |  |
| 2027-01-01 08:03:48 | Norwood (Kelani Ganga) | 0.70 | 🟢 Normal | 0.000 |  |
| 2027-01-01 08:03:15 | Deraniyagala (Kelani Ganga) | 0.43 | 🟢 Normal | 0.000 |  |
| 2027-01-01 07:06:22 | Panadugama (Nilwala Ganga) | 2.98 | 🟢 Normal | 0.000 |  |
| 2027-01-01 07:02:08 | Padiyathalawa (Maduru Oya) | 1.34 | 🟢 Normal | 0.000 |  |
| 2027-01-01 08:02:38 | Moraketiya (Walawe Ganga) | 1.80 | 🟢 Normal | 0.000 |  |
| 2027-01-01 07:03:39 | Dunamale (Aththanagalu Oya) | 1.90 | 🟢 Normal | 0.000 |  |
| 2027-01-01 07:03:47 | Thaldena (Mahaweli Ganga) | 1.34 | 🟢 Normal | 0.000 |  |
| 2027-01-01 08:03:07 | Katharagama (Menik Ganga) | 0.33 | 🟢 Normal | 0.000 |  |
| 2027-01-01 07:09:57 | Putupaula (Kalu Ganga) | 0.55 | 🟢 Normal | 0.000 |  |
| 2027-01-01 07:08:26 | Holombuwa (Kelani Ganga) | 0.43 | 🟢 Normal | 0.000 |  |
| 2027-01-01 08:03:49 | Manampitiya (Mahaweli Ganga) | 2.50 | 🟢 Normal | 0.000 |  |
| 2027-01-01 08:00:36 | Thanthirimale (Malwathu Oya) | 1.25 | 🟢 Normal | 0.000 |  |
| 2027-01-01 07:20:32 | Urawa (Nilwala Ganga) | 0.58 | 🟢 Normal | 0.000 |  |
| 2027-01-01 08:02:10 | Kuda Oya (Kirindi Oya) | 1.50 | 🟢 Normal | 0.000 |  |
| 2027-01-01 07:05:43 | Thanamalwila (Kirindi Oya) | 1.47 | 🟢 Normal | 0.000 |  |
| 2027-01-01 07:14:43 | Rathnapura (Kalu Ganga) | 1.28 | 🟢 Normal | -0.009 |  |
| 2027-01-01 07:04:38 | Badalgama (Maha Oya) | 2.23 | 🟢 Normal | -0.010 |  |
| 2027-01-01 07:01:46 | Siyambalanduwa (Heda Oya) | 1.33 | 🟢 Normal | -0.010 |  |
| 2027-01-01 08:02:56 | Hanwella (Kelani Ganga) | 0.91 | 🟢 Normal | -0.010 |  |
| 2027-01-01 08:02:45 | Magura (Kalu Ganga) | 1.50 | 🟢 Normal | -0.011 |  |
| 2027-01-01 07:02:59 | Moragaswewa (Deduru Oya) | 0.50 | 🟢 Normal | -0.020 |  |
| 2027-01-01 07:02:58 | Peradeniya (Mahaweli Ganga) | 1.80 | 🟢 Normal | -0.021 |  |
| 2027-01-01 07:43:13 | Pitabeddara (Nilwala Ganga) | 0.89 | 🟢 Normal | -0.056 |  |
| 2027-01-01 08:02:54 | Glencourse (Kelani Ganga) | 9.19 | 🟢 Normal | -0.059 |  |
| 2027-01-01 06:59:29 | Thalgahagoda (Nilwala Ganga) | 0.45 | 🟢 Normal | -0.067 |  |
| 2027-01-01 08:02:39 | Kalawellawa (Millakanda) (Kalu Ganga) | 2.35 | 🟢 Normal | -0.071 |  |
| 2027-01-01 07:13:07 | Thawalama (Gin Ganga) | 1.86 | 🟢 Normal | -0.094 |  |

## River Water Level Charts by Station

### Kithulgala (Kelani Ganga)

![Kithulgala](images/stations/kithulgala.png)

### Weraganthota (Mahaweli Ganga)

![Weraganthota](images/stations/weraganthota.png)

### Nakkala (Kumbukkan Oya)

![Nakkala](images/stations/nakkala.png)

### Baddegama (Gin Ganga)

![Baddegama](images/stations/baddegama.png)

### Horowpothana (Yan Oya)

![Horowpothana](images/stations/horowpothana.png)

### Ellagawa (Kalu Ganga)

![Ellagawa](images/stations/ellagawa.png)

### Nagalagam Street (Kelani Ganga)

![Nagalagam Street](images/stations/nagalagam-street.png)

### Wellawaya (Kirindi Oya)

![Wellawaya](images/stations/wellawaya.png)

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

### Deraniyagala (Kelani Ganga)

![Deraniyagala](images/stations/deraniyagala.png)

### Panadugama (Nilwala Ganga)

![Panadugama](images/stations/panadugama.png)

### Padiyathalawa (Maduru Oya)

![Padiyathalawa](images/stations/padiyathalawa.png)

### Moraketiya (Walawe Ganga)

![Moraketiya](images/stations/moraketiya.png)

### Dunamale (Aththanagalu Oya)

![Dunamale](images/stations/dunamale.png)

### Thaldena (Mahaweli Ganga)

![Thaldena](images/stations/thaldena.png)

### Katharagama (Menik Ganga)

![Katharagama](images/stations/katharagama.png)

### Putupaula (Kalu Ganga)

![Putupaula](images/stations/putupaula.png)

### Holombuwa (Kelani Ganga)

![Holombuwa](images/stations/holombuwa.png)

### Manampitiya (Mahaweli Ganga)

![Manampitiya](images/stations/manampitiya.png)

### Thanthirimale (Malwathu Oya)

![Thanthirimale](images/stations/thanthirimale.png)

### Urawa (Nilwala Ganga)

![Urawa](images/stations/urawa.png)

### Kuda Oya (Kirindi Oya)

![Kuda Oya](images/stations/kuda-oya.png)

### Thanamalwila (Kirindi Oya)

![Thanamalwila](images/stations/thanamalwila.png)

### Rathnapura (Kalu Ganga)

![Rathnapura](images/stations/rathnapura.png)

### Badalgama (Maha Oya)

![Badalgama](images/stations/badalgama.png)

### Siyambalanduwa (Heda Oya)

![Siyambalanduwa](images/stations/siyambalanduwa.png)

### Hanwella (Kelani Ganga)

![Hanwella](images/stations/hanwella.png)

### Magura (Kalu Ganga)

![Magura](images/stations/magura.png)

### Moragaswewa (Deduru Oya)

![Moragaswewa](images/stations/moragaswewa.png)

### Peradeniya (Mahaweli Ganga)

![Peradeniya](images/stations/peradeniya.png)

### Pitabeddara (Nilwala Ganga)

![Pitabeddara](images/stations/pitabeddara.png)

### Glencourse (Kelani Ganga)

![Glencourse](images/stations/glencourse.png)

### Thalgahagoda (Nilwala Ganga)

![Thalgahagoda](images/stations/thalgahagoda.png)

### Kalawellawa (Millakanda) (Kalu Ganga)

![Kalawellawa (Millakanda)](images/stations/kalawellawa-(millakanda).png)

### Thawalama (Gin Ganga)

![Thawalama](images/stations/thawalama.png)

![Maintainer](https://img.shields.io/badge/maintainer-nuuuwan-red)
![MadeWith](https://img.shields.io/badge/made_with-python-blue)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)