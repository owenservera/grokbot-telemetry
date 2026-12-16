# sandbox_telemetry_parse — 2026-12-16 09:53:52 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3512335 lines=7679
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3424 |
| `process_role_sample` | 3424 |
| `store_fuse_start` | 821 |
| `egress_tunnel` | 5 |
| `boot_stage` | 4 |
| `host_boot_fetch` | 1 |

## schema (key → value types) by kind

### `boot_stage`

| key | types |
|-----|-------|
| `durationMs` | {'int': 4} |
| `kind` | {'str': 4} |
| `stage` | {'str': 4} |

### `egress_tunnel`

| key | types |
|-----|-------|
| `attempt` | {'int': 5} |
| `exitStatus` | {'int': 2} |
| `kind` | {'str': 5} |
| `outcome` | {'str': 5} |
| `runtimeS` | {'int': 2} |

### `host_boot_fetch`

| key | types |
|-----|-------|
| `durationMs` | {'int': 1} |
| `fromVersion` | {'str': 1} |
| `kind` | {'str': 1} |
| `outcome` | {'str': 1} |
| `reason` | {'str': 1} |
| `swapMs` | {'int': 1} |
| `toVersion` | {'str': 1} |

### `memory_sample`

| key | types |
|-----|-------|
| `chromeBrowserPssKb` | {'int': 3424} |
| `chromeGpuPssKb` | {'int': 3424} |
| `chromeOtherPssKb` | {'int': 3424} |
| `chromeProcesses` | {'int': 3424} |
| `chromeProfiles` | {'int': 3424} |
| `chromeRendererMaxPssKb` | {'int': 3424} |
| `chromeRendererPssKb` | {'int': 3424} |
| `chromeRenderers` | {'int': 3424} |
| `chromeTabs` | {'int': 3424} |
| `chromeTabsProbedProfiles` | {'int': 3424} |
| `chromeUtilityPssKb` | {'int': 3424} |
| `desktopPssKb` | {'int': 3424} |
| `hostPssKb` | {'int': 3424} |
| `kind` | {'str': 3424} |
| `memAvailableKb` | {'int': 3424} |
| `memTotalKb` | {'int': 3424} |
| `otherPssKb` | {'int': 3424} |
| `processes` | {'int': 3424} |
| `pssFallbackProcesses` | {'int': 3424} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 3424} |
| `boundedLogPssKb` | {'int': 3424} |
| `boxNodeOtherPssKb` | {'int': 3424} |
| `cookiePersistPssKb` | {'int': 3424} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 3424} |
| `execDaemonWindowProcesses` | {'int': 3424} |
| `execDaemonWindowPssKb` | {'int': 3424} |
| `kind` | {'str': 3424} |
| `playwrightServerPssKb` | {'int': 3424} |
| `playwrightWorkerPssKb` | {'int': 3424} |
| `sandHostPssKb` | {'int': 3424} |
| `sessionSyncPssKb` | {'int': 3424} |
| `supervisorPssKb` | {'int': 3424} |
| `uaGovernorPssKb` | {'int': 3424} |
| `unrecognizedNodeProcesses` | {'int': 3424} |
| `unrecognizedNodePssKb` | {'int': 3424} |
| `webBotAuthPssKb` | {'int': 3424} |
| `windowRouterPssKb` | {'int': 3424} |
| `xfcePanelPssKb` | {'int': 3424} |
| `xvfbPssKb` | {'int': 3424} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 821} |
| `kind` | {'str': 821} |
| `source` | {'str': 821} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=3424 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
