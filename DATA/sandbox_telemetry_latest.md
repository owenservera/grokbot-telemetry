# sandbox_telemetry_parse — 2026-12-23 03:09:41 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=8143513 lines=17673
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 7943 |
| `process_role_sample` | 7943 |
| `store_fuse_start` | 1775 |
| `egress_tunnel` | 7 |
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
| `attempt` | {'int': 7} |
| `exitStatus` | {'int': 3} |
| `kind` | {'str': 7} |
| `outcome` | {'str': 7} |
| `runtimeS` | {'int': 3} |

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
| `chromeBrowserPssKb` | {'int': 7943} |
| `chromeGpuPssKb` | {'int': 7943} |
| `chromeOtherPssKb` | {'int': 7943} |
| `chromeProcesses` | {'int': 7943} |
| `chromeProfiles` | {'int': 7943} |
| `chromeRendererMaxPssKb` | {'int': 7943} |
| `chromeRendererPssKb` | {'int': 7943} |
| `chromeRenderers` | {'int': 7943} |
| `chromeTabs` | {'int': 7943} |
| `chromeTabsProbedProfiles` | {'int': 7943} |
| `chromeUtilityPssKb` | {'int': 7943} |
| `desktopPssKb` | {'int': 7943} |
| `hostPssKb` | {'int': 7943} |
| `kind` | {'str': 7943} |
| `memAvailableKb` | {'int': 7943} |
| `memTotalKb` | {'int': 7943} |
| `otherPssKb` | {'int': 7943} |
| `processes` | {'int': 7943} |
| `pssFallbackProcesses` | {'int': 7943} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 7943} |
| `boundedLogPssKb` | {'int': 7943} |
| `boxNodeOtherPssKb` | {'int': 7943} |
| `cookiePersistPssKb` | {'int': 7943} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 7943} |
| `execDaemonWindowProcesses` | {'int': 7943} |
| `execDaemonWindowPssKb` | {'int': 7943} |
| `kind` | {'str': 7943} |
| `playwrightServerPssKb` | {'int': 7943} |
| `playwrightWorkerPssKb` | {'int': 7943} |
| `sandHostPssKb` | {'int': 7943} |
| `sessionSyncPssKb` | {'int': 7943} |
| `supervisorPssKb` | {'int': 7943} |
| `uaGovernorPssKb` | {'int': 7943} |
| `unrecognizedNodeProcesses` | {'int': 7943} |
| `unrecognizedNodePssKb` | {'int': 7943} |
| `webBotAuthPssKb` | {'int': 7943} |
| `windowRouterPssKb` | {'int': 7943} |
| `xfcePanelPssKb` | {'int': 7943} |
| `xvfbPssKb` | {'int': 7943} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1775} |
| `kind` | {'str': 1775} |
| `source` | {'str': 1775} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=7943 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
