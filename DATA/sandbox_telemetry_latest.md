# sandbox_telemetry_parse — 2026-12-23 03:08:01 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=8142502 lines=17671
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 7942 |
| `process_role_sample` | 7942 |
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
| `chromeBrowserPssKb` | {'int': 7942} |
| `chromeGpuPssKb` | {'int': 7942} |
| `chromeOtherPssKb` | {'int': 7942} |
| `chromeProcesses` | {'int': 7942} |
| `chromeProfiles` | {'int': 7942} |
| `chromeRendererMaxPssKb` | {'int': 7942} |
| `chromeRendererPssKb` | {'int': 7942} |
| `chromeRenderers` | {'int': 7942} |
| `chromeTabs` | {'int': 7942} |
| `chromeTabsProbedProfiles` | {'int': 7942} |
| `chromeUtilityPssKb` | {'int': 7942} |
| `desktopPssKb` | {'int': 7942} |
| `hostPssKb` | {'int': 7942} |
| `kind` | {'str': 7942} |
| `memAvailableKb` | {'int': 7942} |
| `memTotalKb` | {'int': 7942} |
| `otherPssKb` | {'int': 7942} |
| `processes` | {'int': 7942} |
| `pssFallbackProcesses` | {'int': 7942} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 7942} |
| `boundedLogPssKb` | {'int': 7942} |
| `boxNodeOtherPssKb` | {'int': 7942} |
| `cookiePersistPssKb` | {'int': 7942} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 7942} |
| `execDaemonWindowProcesses` | {'int': 7942} |
| `execDaemonWindowPssKb` | {'int': 7942} |
| `kind` | {'str': 7942} |
| `playwrightServerPssKb` | {'int': 7942} |
| `playwrightWorkerPssKb` | {'int': 7942} |
| `sandHostPssKb` | {'int': 7942} |
| `sessionSyncPssKb` | {'int': 7942} |
| `supervisorPssKb` | {'int': 7942} |
| `uaGovernorPssKb` | {'int': 7942} |
| `unrecognizedNodeProcesses` | {'int': 7942} |
| `unrecognizedNodePssKb` | {'int': 7942} |
| `webBotAuthPssKb` | {'int': 7942} |
| `windowRouterPssKb` | {'int': 7942} |
| `xfcePanelPssKb` | {'int': 7942} |
| `xvfbPssKb` | {'int': 7942} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1775} |
| `kind` | {'str': 1775} |
| `source` | {'str': 1775} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=7942 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
