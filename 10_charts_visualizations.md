# Charts and Visualizations Test

## Pie Chart

```mermaid
pie title Sales by Region
    "North America" : 42.5
    "Europe" : 28.3
    "Asia Pacific" : 18.7
    "Latin America" : 6.2
    "Middle East & Africa" : 4.3
```

---

## Gantt Chart

```mermaid
gantt
    title Project Timeline
    dateFormat  YYYY-MM-DD
    section Design
    Research           :done,    des1, 2024-01-01, 2024-01-05
    Mockups           :active,  des2, 2024-01-06, 2024-01-15
    Prototype         :         des3, 2024-01-16, 2024-01-25
    section Development
    Setup             :done,    dev1, 2024-01-10, 2024-01-12
    Backend           :active,  dev2, 2024-01-15, 2024-02-10
    Frontend          :         dev3, 2024-01-20, 2024-02-15
    section Testing
    Unit Tests        :         test1, 2024-02-01, 2024-02-10
    Integration Tests :         test2, 2024-02-11, 2024-02-20
    section Deployment
    Staging           :         deploy1, 2024-02-21, 2024-02-25
    Production        :         deploy2, 2024-02-26, 2024-02-28
```

---

## Sankey Diagram

```mermaid
sankey-beta
    %%{wrap}%%
    Energy Flow,Energy Source,100
    Energy Source,Coal,30
    Energy Source,Natural Gas,25
    Energy Source,Nuclear,20
    Energy Source,Renewable,15
    Energy Source,Oil,10
    Coal,Power Generation,30
    Natural Gas,Power Generation,20
    Natural Gas,Heating,5
    Nuclear,Power Generation,20
    Renewable,Power Generation,10
    Renewable,Direct Use,5
    Oil,Transportation,8
    Oil,Power Generation,2
    Power Generation,Residential,40
    Power Generation,Commercial,25
    Power Generation,Industrial,7
    Heating,Residential,5
    Direct Use,Industrial,5
```

---

## XY Chart / Quadrant Chart

```mermaid
quadrantChart
    title Product Portfolio Analysis
    x-axis Low Cost --> High Cost
    y-axis Low Value --> High Value
    quadrant-1 High Value / Low Cost
    quadrant-2 High Value / High Cost
    quadrant-3 Low Value / Low Cost
    quadrant-4 Low Value / High Cost
    Product A: [0.3, 0.8]
    Product B: [0.7, 0.9]
    Product C: [0.2, 0.3]
    Product D: [0.8, 0.2]
    Product E: [0.5, 0.6]
```

---

## Pie Chart with Many Segments

```mermaid
pie title Market Share by Company
    "Company A" : 35.2
    "Company B" : 22.8
    "Company C" : 15.6
    "Company D" : 10.4
    "Company E" : 7.3
    "Company F" : 4.2
    "Company G" : 2.8
    "Others" : 1.7
```

---

## Complex Gantt Chart

```mermaid
gantt
    title Software Development Lifecycle
    dateFormat  YYYY-MM-DD
    section Phase 1: Planning
    Requirements Gathering    :done,    req1, 2024-01-01, 2024-01-10
    Feasibility Study         :done,    req2, 2024-01-05, 2024-01-12
    Project Planning          :done,    req3, 2024-01-08, 2024-01-15
    section Phase 2: Design
    System Design             :active,  des1, 2024-01-15, 2024-01-25
    Database Design           :active,  des2, 2024-01-18, 2024-01-28
    UI/UX Design              :         des3, 2024-01-20, 2024-02-05
    section Phase 3: Development
    Backend Development       :         dev1, 2024-01-25, 2024-03-15
    Frontend Development      :         dev2, 2024-02-01, 2024-03-20
    API Integration           :         dev3, 2024-02-15, 2024-03-10
    section Phase 4: Testing
    Unit Testing              :         test1, 2024-03-01, 2024-03-15
    Integration Testing       :         test2, 2024-03-10, 2024-03-25
    User Acceptance Testing   :         test3, 2024-03-20, 2024-04-05
    section Phase 5: Deployment
    Staging Deployment        :         dep1, 2024-04-01, 2024-04-05
    Production Deployment     :         dep2, 2024-04-06, 2024-04-10
    Post-Deployment Support   :         dep3, 2024-04-11, 2024-04-30
```

---

## Validation Checks

- [ ] Pie chart labels are visible
- [ ] Pie chart segments are distinguishable
- [ ] Gantt chart timeline displays correctly
- [ ] Gantt chart tasks show proper duration
- [ ] Sankey diagram flows are readable
- [ ] Quadrant chart axes and labels are clear
- [ ] Quadrant chart data points are positioned correctly
- [ ] Legend is readable
- [ ] Colors are distinguishable
- [ ] Charts scale appropriately
- [ ] Text labels don't overlap
- [ ] Charts render without errors

